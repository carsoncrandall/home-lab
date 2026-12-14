# Hybrid Identity: On-Prem Active Directory to Entra ID with Cloud Sync

This lab connects an on-premises Active Directory domain to Microsoft Entra ID so that an account created on-prem can sign in to Microsoft 365 with the same password. It uses Microsoft Entra Cloud Sync to provision the user to the cloud and password hash sync to carry the credential, which is the core of hybrid identity.

It builds directly on two earlier labs in this repo: the on-prem [Active Directory lab](../active-directory-lab) that stood up the `lab.local` domain, and the [Intune / Entra ID lab](../intune-entra-lab) that set up the cloud tenant. This lab is where the two sides meet.

For the reproducible step-by-step version of this build, see the [build guide](BUILD-GUIDE.md).

## What this lab demonstrates

- Connecting on-premises AD to Entra ID with Entra Cloud Sync
- Handling a non-routable `.local` domain with a routable UPN suffix
- Deploying and registering the Cloud Sync provisioning agent on a dedicated server
- Scoping a sync to a single organizational unit
- Password hash sync: an on-prem account signing in to the cloud with its on-prem password
- Running a multi-server scenario inside an 8 GB host by staggering which VMs are powered on

## Lab environment

| Machine | Role | OS | Address |
|---|---|---|---|
| DC01 | Domain controller for `lab.local`, DNS | Windows Server 2022 Core | 10.0.0.10 |
| SYNC01 | Runs the Entra Cloud Sync provisioning agent | Windows Server 2022 Desktop Experience | 10.0.0.30 |
| Microsoft Entra tenant | `mylab2026.onmicrosoft.com` | Cloud | n/a |

The host is an 8 GB laptop, so the lab was run two VMs at a time rather than all at once. DC01 stayed up throughout, and SYNC01 was powered on only for the sync work.

## Why Cloud Sync instead of Entra Connect

The classic Entra Connect sync engine wants its own SQL instance and a fair amount of memory, which is a poor fit alongside a domain controller on an 8 GB host. Entra Cloud Sync uses a lightweight provisioning agent that reads AD and talks to Entra directly, with no local database, so it runs comfortably on the sync server. For a small, single-forest environment it covers everything this lab needs.

## Build walkthrough

### Preparing Active Directory: the `.local` problem

The on-prem domain is `lab.local`. That suffix is not internet-routable and cannot be verified in Entra, so synced users need a User Principal Name that matches a verified tenant domain. The forest was given an additional UPN suffix matching the tenant:

```powershell
Get-ADForest | Set-ADForest -UPNSuffixes @{Add="mylab2026.onmicrosoft.com"}
```

![UPN suffix added to the forest](images/01-upn-suffix.png)
*The routable `mylab2026.onmicrosoft.com` suffix added alongside `lab.local`.*

A dedicated user was then created for the demonstration, with the routable UPN and placed in the `IT` organizational unit:

```powershell
New-ADUser -Name "Alex Smith" -SamAccountName "asmith" `
  -UserPrincipalName "asmith@mylab2026.onmicrosoft.com" `
  -Path "OU=IT,DC=lab,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Set password") -Enabled $true
```

![asmith created with the routable UPN](images/02-new-user.png)
*`asmith` created in OU=IT with the `@mylab2026.onmicrosoft.com` UPN.*

A fresh account was used rather than an existing cloud-only user, to avoid a soft-match conflict during provisioning.

### Standing up the sync server and agent

SYNC01 was built as a Server 2022 Desktop Experience VM with two network adapters: one on the internal lab switch to reach DC01, and one on an external switch for internet access to Entra. It was joined to `lab.local`, then the Entra Cloud Sync provisioning agent was downloaded from the Entra admin center, installed, and registered against the tenant with password hash sync selected.

![Provisioning agent active](images/03-agent-active.png)
*The Cloud Sync provisioning agent on SYNC01 registered and active in the tenant.*

### Scoping and configuring the sync

A new Cloud Sync configuration was created for `lab.local`, scoped to only the `IT` OU so that just the demonstration account would sync, with password hash sync enabled.

A detail worth recording: the scoping filter requires the organizational unit's full distinguished name, `OU=IT,DC=lab,DC=local`, not just the name `IT`. Entering the bare name left the target out of scope and caused provisioning to fail until the full DN was used.

![Cloud Sync configuration healthy](images/04-config-healthy.png)
*The configuration healthy, with password hash sync enabled.*

![Scoping filter set to the IT OU](images/05-scoping-filter.png)
*The sync scoped to the IT organizational unit. The list shows the OU by its short name; it is added using the full distinguished name, `OU=IT,DC=lab,DC=local`.*

### Provisioning and verifying the user

With the configuration enabled, `asmith` was pushed to the cloud using Provision on demand and then confirmed in the Entra admin center as a directory-synced account rather than a cloud-only one.

![asmith directory-synced in Entra](images/06-directory-synced.png)
*`asmith` in Entra showing on-premises sync enabled, sourced from the on-prem directory.*

### Password hash sync in action

The payoff: signing in to Microsoft 365 as `asmith@mylab2026.onmicrosoft.com` using the password that was set on-premises in Active Directory, with no separate cloud password.

![asmith signed in to the cloud](images/07-cloud-signin.png)
*An on-prem account signing in to the cloud with its on-prem password. This is hybrid identity working end to end.*

## Troubleshooting notes: extending to hybrid device join

The planned next step was to make the Windows 11 client a Microsoft Entra hybrid joined device, so that it would be both domain-joined to `lab.local` and registered in Entra at the same time. The user-sync portion above is complete and verified; the device join is documented here as work in progress, along with what was diagnosed.

Progress made:

- The Windows 11 client was domain-joined to `lab.local` and confirmed with `dsregcmd /status` showing `DomainJoined : YES`.
- A Service Connection Point was written into AD so the device could discover the tenant, confirmed with `Configuration complete!`.

![Windows 11 domain-joined](images/08-domain-joined.png)
*The Windows 11 client domain-joined: `dsregcmd` shows `DomainJoined : YES` and `AzureAdJoined : NO`, the correct pre-hybrid state.*

![SCP written to Active Directory](images/09-scp-complete.png)
*The Service Connection Point written to the forest so domain-joined devices can discover the tenant.*

Where it stopped, and the diagnosis:

- Device registration failed at the join phase. `dsregcmd /status` reported `error_missing_device`, meaning the device had no matching object in Entra to register against.
- In a Cloud Sync environment (unlike classic Entra Connect), the computer object has to be synchronized up to Entra by the separate device sync feature before hybrid join can complete. Enabling device sync and provisioning the computer object on demand is the intended path.
- Enabling device sync required the provisioning agent, which had stopped reporting and would not re-register. The failure was traced to the provisioning agent's use of its group Managed Service Account (gMSA): `Install-ADServiceAccount` could not retrieve the gMSA password on the sync server.
- Each layer underneath was then ruled out methodically and found healthy: the domain admin credential (confirmed with `runas`), the computer's secure channel (`Test-ComputerSecureChannel` returned True), time sync between the member and the DC, DNS and the DC locator (`nltest /dsgetdc` resolved DC01), LDAP (389), AD Web Services (9389) and RPC (135) reachability, and the KDS root key, which was present and effective in the forest from the day the lab was first built.
- Despite every layer testing healthy, the gMSA retrieval kept failing, with the error alternating between "unable to contact the server" and "the server has rejected the client credentials" across identical retries. That non-deterministic pattern points to an intermittent AD Web Services and Kerberos link between the sync server and the domain controller on a single memory-constrained host, rather than a configuration fault.

![Connectivity verified, gMSA install still failing](images/10-connectivity-ruled-out.png)
*The DC locator, DNS, and RPC checks all succeed, yet `Install-ADServiceAccount` still fails. Across identical retries the error alternated between a connectivity failure and a credential rejection, the signature of an intermittent link rather than a misconfiguration.*

Future work: complete the device join with more resource headroom, giving the domain controller and sync server more memory and a stable link, then get the provisioning agent's gMSA to install cleanly, enable device sync, provision the computer object, and verify `dsregcmd /status` reports both `DomainJoined : YES` and `AzureAdJoined : YES`.

## Related labs

- [Active Directory lab](../active-directory-lab): the on-prem `lab.local` domain this lab syncs from.
- [Intune / Entra ID lab](../intune-entra-lab): the cloud tenant and endpoint management this lab connects to.
