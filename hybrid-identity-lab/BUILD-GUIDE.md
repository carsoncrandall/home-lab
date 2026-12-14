# Hybrid Identity Lab (User Sync): Build Guide

Reproducible steps to connect an on-premises Active Directory domain to Microsoft Entra ID with Entra Cloud Sync, so an on-prem account can sign in to the cloud with its on-prem password via password hash sync.

Pair this with the [README](README.md), which is the narrative write-up with screenshots. This build continues the [Active Directory lab](../active-directory-lab) and the [Intune / Entra ID lab](../intune-entra-lab).

## Prerequisites

- A working on-prem domain controller for `lab.local` (DC01) from the Active Directory lab.
- A Microsoft Entra tenant with a verified `*.onmicrosoft.com` domain, from the Intune / Entra ID lab.
- A spare VM for the sync agent (SYNC01), Windows Server 2022 Desktop Experience.
- Hybrid Identity Administrator (or Global Administrator) for the tenant, and Domain/Enterprise Admin on-prem.
- An 8 GB host runs this comfortably two VMs at a time. Keep DC01 up; power SYNC01 on for the sync work.

## Lab values used (substitute your own)

| Item | Value |
|---|---|
| On-prem domain | `lab.local` (NetBIOS `LAB`) |
| Entra tenant | `mylab2026.onmicrosoft.com` |
| DC01 (domain controller) | `10.0.0.10` |
| SYNC01 (sync agent) | `10.0.0.30` |
| Demo user | Alex Smith / `asmith` |
| Target OU | `OU=IT,DC=lab,DC=local` |

## Phase 1: Build and join the sync server

**On SYNC01**, as a local administrator, in an elevated PowerShell.

1. Give it two adapters in Hyper-V: one on the internal lab switch (reaches DC01) and one on an external switch (internet to Entra). Identify and name them:
```powershell
Get-NetAdapter | Select Name, MacAddress, Status
Rename-NetAdapter -Name "Ethernet"   -NewName "Internet"
Rename-NetAdapter -Name "Ethernet 2" -NewName "Lab"
```
2. Set the Lab adapter static with the DC as DNS and no gateway; leave Internet on DHCP:
```powershell
New-NetIPAddress -InterfaceAlias "Lab" -IPAddress 10.0.0.30 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Lab" -ServerAddresses 10.0.0.10
```
3. Confirm both paths, then join the domain:
```powershell
nslookup lab.local            # resolves to 10.0.0.10
ping 8.8.8.8                   # internet over the Internet adapter
Add-Computer -DomainName "lab.local" -NewName "SYNC01" -Credential LAB\Administrator -Restart
```

## Phase 2: Prepare Active Directory

**On DC01**, in PowerShell. The `lab.local` suffix is not routable, so synced users need a UPN matching the verified tenant domain.

1. Add the routable UPN suffix to the forest:
```powershell
Get-ADForest | Set-ADForest -UPNSuffixes @{Add="mylab2026.onmicrosoft.com"}
(Get-ADForest).UPNSuffixes
```
2. Create a dedicated demo user with that UPN, in the IT OU. Use a fresh account to avoid a soft-match with any existing cloud-only user:
```powershell
New-ADUser -Name "Alex Smith" -SamAccountName "asmith" `
  -UserPrincipalName "asmith@mylab2026.onmicrosoft.com" `
  -Path "OU=IT,DC=lab,DC=local" `
  -AccountPassword (Read-Host -AsSecureString "Set password") -Enabled $true
Get-ADUser asmith | Select Name, UserPrincipalName
```

## Phase 3: Install and register the Cloud Sync agent

The provisioning agent runs under a group Managed Service Account (gMSA), which requires a **KDS root key** in the forest. Confirm one exists first.

1. **On DC01**, check for a KDS root key:
```powershell
Get-KdsRootKey
```
If none is returned, create one. In a single-DC lab you can back-date the effective time so it is usable immediately (never do this in multi-DC production):
```powershell
Add-KdsRootKey -EffectiveTime ((Get-Date).AddHours(-10))
```
2. **On SYNC01**, turn off IE Enhanced Security for administrators (Server Manager, Local Server), open the Entra admin center, go to **Identity, Hybrid management, Microsoft Entra Connect, Cloud sync**, and **Download on-premises agent**.
3. Run the installer, then step through the configuration wizard:
   - **Authenticate to Entra:** sign in with your cloud Hybrid Identity / Global Administrator.
   - **Configure Service Account:** create the default gMSA, authenticating with an on-prem domain admin.
   - **Connect Active Directory:** add `lab.local`, authenticating with the on-prem domain admin.
   - **Confirm.**
4. In the Entra admin center, confirm the agent shows **active / healthy** on the Cloud sync **Agents** page.

## Phase 4: Create and scope the sync configuration

In the Entra admin center, under Cloud sync.

1. **New configuration**, select `lab.local`.
2. **Scoping filters**, choose **Sync selected organizational units**, and enter the OU's **full distinguished name**: `OU=IT,DC=lab,DC=local`. Entering just the name `IT` leaves the target out of scope and provisioning fails.
3. Enable **password hash sync**.
4. **Enable** the configuration.

## Phase 5: Provision and verify

1. On the configuration, use **Provision on demand**, enter the user, and provision.
2. In Entra ID, **Users**, open Alex Smith and confirm **On-premises sync enabled: Yes** (directory-synced, not cloud-only).
3. In a private browser window, sign in at `portal.office.com` as `asmith@mylab2026.onmicrosoft.com` using the **on-prem password** from Phase 2. Success here is hybrid identity working end to end.

## Notes and gotchas

- **Non-routable domain:** `.local` cannot be verified in Entra, so synced users need a UPN suffix matching the verified tenant domain.
- **Scoping needs the full DN:** `OU=IT,DC=lab,DC=local`, not `IT`.
- **Fresh demo user:** avoids a soft-match conflict with an existing cloud-only account.
- **KDS root key:** must exist in the forest, or the gMSA the agent runs under cannot work.
- **RAM budget:** two VMs at a time on an 8 GB host; keep DC01 up and power SYNC01 on for sync.
- **Stable AD link matters:** the agent and gMSA depend on a reliable AD Web Services and Kerberos path between the sync server and the DC. See the [README troubleshooting notes](README.md#troubleshooting-notes-extending-to-hybrid-device-join) for what an intermittent link looks like.

## Related labs

- [Active Directory lab](../active-directory-lab): the on-prem `lab.local` domain this lab syncs from.
- [Intune / Entra ID lab](../intune-entra-lab): the cloud tenant and endpoint management this lab connects to.
- [Hybrid Identity README](README.md): the narrative write-up with screenshots.
