# Active Directory Lab: Build Guide (Hyper-V, Server Core + RSAT)

A reproducible, step-by-step guide to building a working Active Directory domain on Hyper-V: a headless Windows Server 2022 Core domain controller, a domain-joined Windows 11 client, and remote administration with RSAT. Sized to run on an 8 GB host.

> This is the build guide. For the project write-up, with results, screenshots, and the problems I hit and solved, see [README.md](README.md).

## Why Server Core

Server Core has no desktop, so it runs in about 2 GB instead of the 4 GB the full GUI wants, which is what makes two VMs viable on an 8 GB host. The GUI management tools (Active Directory Users and Computers, Group Policy Management) move to the Windows 11 client through RSAT, which is how servers are administered in production. You practice both PowerShell on the DC and remote GUI management from the client.

## Target Setup

| Role | VM | Notes |
|---|---|---|
| Domain Controller | Windows Server 2022 **Core** | Runs AD DS and DNS, domain `lab.local`, no desktop |
| Client + admin console | Windows 11 | Joined to the domain, runs RSAT to manage the DC |
| Networks | Hyper-V **Internal** switch for lab traffic, **External** switch for client internet | Isolated lab plus a route for downloads |

## Memory Budget (8 GB host)

| Consumer | RAM |
|---|---|
| Host OS | ~2.5 GB |
| Server Core DC | 2 GB |
| Windows 11 client | 3 GB |

This is tight. On an 8 GB host, running the DC and client together (needed for domain join, RSAT, and policy testing) can exhaust physical memory and force the host to swap. Running the client at 3 GB rather than 4 GB keeps total demand within physical RAM. Keep any other VMs shut down and close other apps on the host.

## Addressing

| Item | Value |
|---|---|
| Network | `10.0.0.0/24` |
| Domain Controller | `10.0.0.10` (static) |
| Client | `10.0.0.20` (static, on the Internal switch) |
| Domain | `lab.local` |

You will need the Windows Server 2022 evaluation ISO (free, 180 days) downloaded on the host before starting, since the Internal switch has no internet.

## Which VM and Account per Step

| Step | VMs up | Signed in as |
|---|---|---|
| 1-4 (build and promote DC) | DC only | DC local Administrator |
| 5 (join client) | Both | Client local account (join prompts for domain admin) |
| 6 (install RSAT) | Client only, on internet | Client local administrator |
| 7 (OUs, users, groups) | DC only (PowerShell) or Both (ADUC) | `LAB\Administrator` |
| 8 (Group Policy) | Both | `LAB\Administrator` on the client |
| 9 (help desk tasks) | Both | `LAB\Administrator` to administer, `LAB\jdoe` to verify |

Rule of thumb: once the client is joined, any AD work needs the domain admin account, and testing a normal user means signing in as that domain user.

---

## Step 1: Create the Internal Virtual Switch

Hyper-V uses virtual switches instead of VirtualBox-style internal networks.

1. Open **Hyper-V Manager**.
2. In the **Actions** pane, click **Virtual Switch Manager**.
3. Select **New virtual network switch**, choose **Internal**, click **Create Virtual Switch**.
4. Name it `AD-Lab-Internal`. Click **OK**.

"Internal" lets the two VMs and the host talk to each other but not to the real network. That is the isolation you want for the lab.

---

## Step 2: Create and Install the Server Core VM

1. In Hyper-V Manager: **Action**, then **New**, then **Virtual Machine**.
2. Name it `DC01`.
3. **Generation**: **Generation 2**.
4. **Memory**: assign `2048` MB, leave **Dynamic Memory** enabled.
5. **Networking**: connect to `AD-Lab-Internal`.
6. **Virtual Hard Disk**: new VHDX, `30` GB dynamic. Server Core AD needs far less than the usual 60 GB.
7. **Installation Options**: install from the Server 2022 ISO.
8. Finish, start the VM, and connect.
9. At the edition screen, choose **Windows Server 2022 Standard** (the plain entry, **not** "Desktop Experience"). That is Server Core.
10. Set the local Administrator password and finish.

When Core boots you get a single command prompt window, no desktop. That is correct.

If the VM will not boot the ISO on Gen 2, confirm Secure Boot uses the **Microsoft Windows** template under the VM's **Settings**, **Security**.

---

## Step 3: Prepare the Server (on the DC)

Server 2022 Core boots into **SConfig**, a numbered menu. Type **15** (Exit to command line) to drop to a PowerShell prompt. To bring SConfig back later, type `sconfig`.

Rename the server:

```powershell
Rename-Computer -NewName "DC01" -Restart
```

After the reboot, set a static IP. A domain controller must not use a changing address:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.0.10 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
```

Run `Get-NetAdapter` first to confirm the interface name is `Ethernet`, and adjust if not. The DC points DNS at itself (`127.0.0.1`) because it is about to become the DNS server.

---

## Step 4: Install AD DS and Promote to Domain Controller (on the DC)

Install the role:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

Promote to a domain controller by creating a new forest:

```powershell
Install-ADDSForest -DomainName "lab.local" -DomainNetbiosName "LAB" -InstallDns
```

Set a Directory Services Restore Mode (DSRM) password when prompted and note it. The server reboots itself when promotion finishes. A DNS delegation warning is safe to ignore in a lab. After the reboot, log in as `LAB\Administrator` and confirm the domain with `Get-ADDomain`.

---

## Step 5: Prepare and Join the Windows 11 Client

The client needs the DC running, and you sign in with the client's local account (the domain account does not exist on it yet). The join prompts for domain admin credentials.

1. In the client's Hyper-V settings, attach its network adapter to `AD-Lab-Internal`.
2. Give the client a static IP in the DC's range. The Internal switch has no DHCP, so without this the client self-assigns a `169.254.x.x` address that cannot reach the DC. In PowerShell as Administrator on the client:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.0.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.0.10
```

Pointing DNS at the DC is the step that makes or breaks the domain join.

3. Confirm connectivity and name resolution:

```powershell
ping 10.0.0.10
nslookup lab.local
```

`nslookup` should return `10.0.0.10` for `lab.local`. Fix DNS before continuing if it does not.

4. Join the domain:

```powershell
Add-Computer -DomainName "lab.local" -Credential LAB\Administrator -Restart
```

The client reboots domain-joined, and you can sign in with a domain account.

### Optional: dual-adapter setup to keep internet and lab at once

A static lab IP on the client's only adapter means it loses internet on the lab switch. The cleaner approach is two adapters: one on an External switch using DHCP for internet, one on `AD-Lab-Internal` using the static lab IP. With the VM powered off, add a second network adapter in Hyper-V settings and attach it to `AD-Lab-Internal`.

Rename the adapters so they are easy to tell apart (`Get-NetAdapter` to list them, match by MAC in the VM settings):

```powershell
Rename-NetAdapter -Name "Ethernet"   -NewName "Internet"
Rename-NetAdapter -Name "Ethernet 2" -NewName "Lab"
```

Internet NIC on DHCP:

```powershell
Set-NetIPInterface -InterfaceAlias "Internet" -Dhcp Enabled
Set-DnsClientServerAddress -InterfaceAlias "Internet" -ResetServerAddresses
```

Lab NIC static, with **no default gateway** (only the Internet NIC should have one, or web traffic tries to route through the dead lab network):

```powershell
New-NetIPAddress -InterfaceAlias "Lab" -IPAddress 10.0.0.20 -PrefixLength 24
Set-DnsClientServerAddress -InterfaceAlias "Lab" -ServerAddresses 10.0.0.10
```

If internet DNS gets flaky with both NICs up, make the client prefer the Internet NIC with a lower interface metric:

```powershell
Set-NetIPInterface -InterfaceAlias "Internet" -InterfaceMetric 10
Set-NetIPInterface -InterfaceAlias "Lab"      -InterfaceMetric 50
```

---

## Step 6: Install RSAT on the Windows 11 Client

RSAT puts the full graphical AD consoles on the client, managing the headless DC remotely. The client must be on an internet-connected switch for this step, since the features come from Windows Update. Open PowerShell as Administrator:

```powershell
# Active Directory tools (ADUC, PowerShell module)
Add-WindowsCapability -Online -Name "Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0"

# Group Policy Management Console
Add-WindowsCapability -Online -Name "Rsat.GroupPolicy.Management.Tools~~~~0.0.1.0"
```

If the client is on the isolated switch with no internet, install RSAT before moving it to `AD-Lab-Internal`, or temporarily attach it to a switch with internet. Confirm each tool installed:

```powershell
Get-WindowsCapability -Online -Name "Rsat.ActiveDirectory*" | Select Name, State
```

State should read **Installed**. ADUC and Group Policy Management then appear under **Windows Tools** in the Start menu, or launch ADUC with `dsa.msc`. It connects to `lab.local` automatically because the client is domain-joined.

---

## Step 7: Create OUs, Users, and Groups

Signed in as `LAB\Administrator`. You can work on the DC in PowerShell or on the client in ADUC; a local account on the client has no rights in the domain.

In the ADUC GUI: right-click the domain, **New**, **Organizational Unit**, and build out `IT`, `HR`, `Sales`. Right-click an OU to add users and groups.

In PowerShell on the DC, run each command as a single line:

```powershell
New-ADOrganizationalUnit -Name "IT" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "HR" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Sales" -Path "DC=lab,DC=local"
New-ADUser -Name "Jane Doe" -SamAccountName "jdoe" -UserPrincipalName "jdoe@lab.local" -Path "OU=IT,DC=lab,DC=local" -AccountPassword (Read-Host -AsSecureString "Enter password") -Enabled $true
New-ADGroup -Name "IT-Staff" -GroupScope Global -Path "OU=IT,DC=lab,DC=local"
Add-ADGroupMember -Identity "IT-Staff" -Members "jdoe"
```

The `Enter password` prompt is for the new user, not your admin password, and characters do not show as you type. Note that in the Server Core console, trying to continue a command onto a second line does not work reliably, so keep each command on one line.

Verify:

```powershell
Get-ADOrganizationalUnit -Filter * | Select Name
Get-ADUser -Filter * | Select Name, SamAccountName
Get-ADGroupMember -Identity "IT-Staff" | Select Name
```

`Get-ADUser` also lists the built-in accounts (Administrator, Guest, krbtgt); those are normal.

**Deleting an OU** (if you need to redo one): OUs are created with accidental-deletion protection on, so a plain delete is refused with a "leaf object" error. Clear protection first, then delete. Add `-Recursive` if the OU still contains objects:

```powershell
Set-ADOrganizationalUnit -Identity "OU=IT,DC=lab,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=IT,DC=lab,DC=local" -Recursive -Confirm:$false
```

---

## Step 8: Apply Group Policy (from the client)

Signed in as `LAB\Administrator` on the client, with both VMs up. Open **Group Policy Management** (or `gpmc.msc`). The three policies below each show a different kind of control.

### 8a. Password policy: OU-linked GPO for demonstration, FGPP for real enforcement

The OU-linked GPO demonstrates GPO creation and linking. The Fine-Grained Password Policy is what actually enforces a password rule.

**Why the OU-linked GPO does not enforce:** a password policy inside an ordinary GPO is a **Computer Configuration** setting, and it only governs the **local** accounts on computers the GPO applies to. Domain account password rules come only from the **Default Domain Policy** or a **Fine-Grained Password Policy (FGPP)**. Also, a GPO linked to the `IT` OU applies to objects in that OU, and the `IT` OU holds the user (jdoe), not the client computer, so the computer-scoped setting never lands. This is expected, not a failure.

**Part 1: the demonstration GPO**

1. Right-click the `IT` OU, **Create a GPO in this domain and Link it here**. Name it `IT-Password-Policy`.
2. Right-click the GPO, **Edit**.
3. Go to **Computer Configuration**, **Policies**, **Windows Settings**, **Security Settings**, **Account Policies**, **Password Policy**.
4. Set a minimum password length of 12, and close the editor.

Evidence for this part is the GPO's **Settings** tab in Group Policy Management, not a `gpresult` line (which will not appear, per above).

**Part 2: a Fine-Grained Password Policy that enforces (on the DC)**

FGPPs apply to a **group**. Create the policy:

```powershell
New-ADFineGrainedPasswordPolicy -Name "IT-Staff-FGPP" -Precedence 10 -MinPasswordLength 12 -ComplexityEnabled $true -MinPasswordAge "1.00:00:00" -MaxPasswordAge "60.00:00:00" -PasswordHistoryCount 5 -LockoutThreshold 5 -LockoutDuration "0.00:30:00" -LockoutObservationWindow "0.00:30:00"
```

Apply it to the `IT-Staff` group:

```powershell
Add-ADFineGrainedPasswordPolicySubject -Identity "IT-Staff-FGPP" -Subjects "IT-Staff"
```

Confirm it governs the user:

```powershell
Get-ADFineGrainedPasswordPolicy -Identity "IT-Staff-FGPP" | Select Name, Precedence, MinPasswordLength, AppliesTo
Get-ADUserResultantPasswordPolicy -Identity "jdoe"
```

`Get-ADUserResultantPasswordPolicy` should return `IT-Staff-FGPP`. To prove enforcement, attempt a too-short password (it is rejected), then a compliant one (accepted):

```powershell
Set-ADAccountPassword -Identity "jdoe" -Reset -NewPassword (Read-Host -AsSecureString "New password")
```

Keep the `IT-Password-Policy` GPO alongside the FGPP: the GPO shows GPO creation and linking, the FGPP does the real enforcement.

### 8b. Mapped network drive (user setting)

Create a shared folder on the DC to map to:

```powershell
New-Item -Path "C:\Shares\Company" -ItemType Directory
New-SmbShare -Name "Company" -Path "C:\Shares\Company" -FullAccess "LAB\Domain Admins" -ChangeAccess "LAB\Domain Users"
```

Then, in Group Policy Management on the client:

1. Create and link a GPO on the `IT` OU named `IT-Mapped-Drive`, then **Edit** it.
2. Go to **User Configuration**, **Preferences**, **Windows Settings**, **Drive Maps**.
3. Right-click, **New**, **Mapped Drive**.
4. Action: **Create**. Location: `\\DC01\Company`. Tick **Reconnect**. Drive letter: `S:`.
5. Apply and close.

This is a User Configuration setting, so the user account must sit **in the `IT` OU** for it to apply. Group membership does not make Group Policy apply; only the user object's OU location does. If a user landed in the default `Users` container, move it:

```powershell
Move-ADObject -Identity "CN=Jane Doe,CN=Users,DC=lab,DC=local" -TargetPath "OU=IT,DC=lab,DC=local"
```

### 8c. Disable Control Panel access (lockdown)

1. Create and link a GPO on the `IT` OU named `IT-Lockdown`, then **Edit** it.
2. Go to **User Configuration**, **Policies**, **Administrative Templates**, **Control Panel**.
3. Open **Prohibit access to Control Panel and PC settings**, set it to **Enabled**, apply, and close.

This blocks both the classic Control Panel and the Settings app for affected users.

### Apply and verify

Sign in to the client as the target user, then refresh and check:

```powershell
gpupdate /force
gpresult /r
```

Expect **two** GPOs in the user-scope output: `IT-Mapped-Drive` and `IT-Lockdown`. `IT-Password-Policy` will not appear, because it is computer-scoped (see 8a). With both user GPOs applied, the user sees an `S:` drive in File Explorer and a restriction message when opening Control Panel or Settings.

---

## Step 9: Help Desk Tasks

Everyday tasks a Tier 1 support role handles. Order matters, because some tasks undo earlier ones. Two roles are in play: **Admin** (`LAB\Administrator`, does the actions on the DC or in ADUC) and **User** (`LAB\jdoe` on the client, used to verify). Keep the DC signed in as Admin throughout.

### Reset a password

```powershell
Set-ADAccountPassword -Identity "jdoe" -Reset -NewPassword (Read-Host -AsSecureString "New password")
```

A successful reset prints nothing. Verify by signing in to the client as the user with the new password.

### Unlock a locked account

Cause a lockout first (fail the sign-in past the FGPP's 5-attempt threshold), which also exercises the lockout policy. Confirm, unlock, and confirm again on the DC:

```powershell
Get-ADUser jdoe -Properties LockedOut | Select Name, LockedOut
Unlock-ADAccount -Identity "jdoe"
Get-ADUser jdoe -Properties LockedOut | Select Name, LockedOut
```

`LockedOut` should go from `True` to `False`. (This also produces Security log event 4740 on the DC.)

### Move a user to another OU

Do this last, since moving the user out of the `IT` OU removes the IT-linked GPOs:

```powershell
Move-ADObject -Identity "CN=Jane Doe,OU=IT,DC=lab,DC=local" -TargetPath "OU=Sales,DC=lab,DC=local"
Get-ADUser jdoe | Select DistinguishedName
```

It should now read `OU=Sales`. Reverse the paths to move the user back under the IT GPOs.

---

## Common Snags

- **Client cannot ping the DC / self-assigned a 169.254 address:** the Internal switch has no DHCP, so both ends need a static IP. Set the client to `10.0.0.20` in the same `10.0.0.0/24` range (Step 5).
- **Client loses internet after setting the lab IP:** a single adapter with a static lab IP cannot also reach the internet. Flip it back to DHCP when you need the web, or use the dual-adapter setup (Step 5).
- **Host runs out of memory with both VMs up:** 8 GB cannot cover the host, a 2 GB DC, and a 4 GB client at once. Drop the client to 3 GB and keep other VMs off.
- **Domain join fails with "domain could not be found":** almost always DNS. The client must use the DC's IP (`10.0.0.10`) as its only DNS server. Re-check Step 5.
- **Ping still fails after both have IPs:** the DC firewall blocks ICMP by default. Allow it on the DC: `Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In`.
- **RSAT install fails or hangs:** the client has no internet on the isolated switch. Install while on an internet switch, then move back (Step 6). A `.` typed where a `-` belongs in the capability name also installs nothing without an obvious error, so check the hyphen in `DS-LDS` and confirm with `Get-WindowsCapability`.
- **ADUC on the client cannot connect:** the client must be domain-joined and signed in as a domain admin, or run ADUC with `runas` using domain credentials.
- **Multi-line commands break on the Server Core console:** the console does not reliably continue a command onto a second line. Run each command as a single line. Watch for cmdlet name typos too (`ForEachObject` instead of `ForEach-Object`), which hand-typing introduces easily.
- **`Remove-ADOrganizationalUnit` says "can only be performed on a leaf object":** the OU still contains objects, or is still protected. Clear protection, then add `-Recursive`. If a child is still protected: `Get-ADObject -SearchBase "OU=IT,DC=lab,DC=local" -Filter * | Set-ADObject -ProtectedFromAccidentalDeletion $false`.

## What You Build

- A Windows Server 2022 domain controller (AD DS, DNS, new forest), run headless as Server Core
- A domain-joined Windows 11 client, managed remotely with RSAT
- OUs, a user, and a group, created in both PowerShell and the GUI
- Group Policy: a password policy, a mapped drive, and a Control Panel lockdown
- A Fine-Grained Password Policy applied to a group, with real enforcement
- Help desk operations: password reset, account unlock, moving users between OUs
