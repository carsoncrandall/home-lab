# Intune / Entra ID Lab: Build Guide

A reproducible, step-by-step guide to building a cloud endpoint management environment: an Entra ID tenant from an Intune trial, a Windows 11 device enrolled into Intune, and the device managed with a compliance policy, a configuration profile, an app deployment, and Conditional Access.

> This is the build guide. For the project write-up, with results, screenshots, and the problems I hit and how I solved them, see [README.md](README.md).

> A note on these steps: Microsoft renames buttons and moves menus in these portals fairly often (you may see "Add" where this says "Create", or a slightly different menu path). The guide describes what you are configuring and which portal it lives in, so adapt the exact clicks to whatever the portal shows you. The PowerShell and verification commands do not drift.

## What this builds

- A cloud tenant: Entra ID plus Intune, created from a single trial signup
- A test user, a security group, and licensing
- A Windows 11 device joined to Entra ID and enrolled in Intune
- A compliance policy (BitLocker), a configuration profile (Control Panel lockdown), and an app deployment
- A Conditional Access policy requiring a compliant device

## Where the work happens

Unlike an on-prem lab, this spans three web portals plus the device:

- **M365 admin** = admin.microsoft.com (users, licenses, billing)
- **Intune admin** = intune.microsoft.com (devices, compliance, configuration profiles, apps, MDM authority)
- **Entra admin** = entra.microsoft.com (groups, MDM auto-enrollment scope, Conditional Access)
- **The Windows 11 VM** = the device being enrolled and managed

All three portals use the same admin sign-in.

## Prerequisites and gotchas (read first)

- **A credit card is needed for verification.** The trial uses it for identity verification, not a charge, but the trial can auto-convert to paid after 30 days. Turn off recurring billing right after signup (M365 admin, Billing, Your products) so it never charges, and note the real end date.
- **MFA is mandatory.** Every Intune sign-in, including the trial, requires MFA. Set it up on the admin account at first sign-in; an authenticator app is easiest.
- **Windows 11 edition matters.** Entra join and automatic MDM enrollment need Windows 11 **Pro, Enterprise, or Education**, not Home. Check with `winver` before the enrollment step.
- **The base Intune trial does not include Entra premium.** Automatic enrollment and Conditional Access need Entra ID P1/P2, which the standalone Intune Plan 1 trial does not carry. You activate a separate free Entra ID P2 trial for those (covered in the relevant steps).
- **If the device is already domain-joined, un-join it first.** A device joined to an on-prem AD domain hides the "Join this device to Microsoft Entra ID" option. Leave the domain (return it to a workgroup) before enrolling, and make sure you have a local admin account to log back in with.
- **Take a checkpoint of the VM before enrolling.** Enrollment and the BitLocker work are both easier to recover from a snapshot.

---

## Step 1: Create the tenant

1. In a browser, go to the Microsoft Intune free trial signup page (search "Intune free trial sign up" and use the learn.microsoft.com / Intune setup account link).
2. Enter an email and choose to **set up a new account** (do not combine with an existing work/school account; that cannot be undone).
3. Add a name, phone, company name (anything), company size, and region.
4. Verify the phone number with the texted code.
5. Choose a username and domain name; this becomes `yourname.onmicrosoft.com`. Pick something clean, since it shows in every portal screenshot.
6. Add the payment method for verification.
7. Finish. You now have an Entra ID tenant, an Intune subscription, and a Global Administrator account.

Immediately after: go to **M365 admin**, Billing, Your products, and **turn off recurring billing** on the trial so it cannot convert to a paid charge.

## Step 2: Secure and confirm the tenant

1. Sign in to **Intune admin** (intune.microsoft.com).
2. Complete the MFA setup prompt on the admin account.
3. Confirm the MDM authority: **Tenant administration**, tenant details, MDM authority should read **Microsoft Intune** (set by default on the trial).

Note: the signup account is Global Administrator, which is not recommended for daily use. In production you would create a separate, lower-privilege Intune Administrator account.

## Step 3: Users, groups, and licenses

1. In **M365 admin**, Users, Active users, create a test user (e.g. `jdoe@yourtenant.onmicrosoft.com`).
2. In **Entra admin**, create a security group (e.g. `IT-Staff`) and add the user as a member. Intune assigns everything through Entra groups.
3. Assign the user an Intune license: **M365 admin**, Users, click the user, Licenses and apps, tick **Intune**, Save. If it errors about usage location, set the user's usage location first, then assign.

Note on groups: a group containing only a user shows "0 devices, 1 user". That is fine; a policy assigned to a user group applies to the devices that user enrolls.

## Step 4: Enable automatic enrollment

This requires Entra ID P1/P2, which the base Intune trial lacks. When you open the setting below, the portal will offer a **free Entra ID P2 trial**; activate it (confirm it is the free trial, not a paid upgrade), then assign the P2 license to your admin account in M365 admin the same way you licensed the user.

1. In **Entra admin**, go to Devices, **Mobility (MDM and MAM)**, **Microsoft Intune**.
2. Set the **MDM user scope** to **All** (or scoped to your group), and Save.

This makes a device auto-enroll into Intune when it joins Entra ID.

Also check, under Entra admin, Devices, Device settings, that **Users may join devices to Microsoft Entra** is set appropriately (All is fine for a lab) so the user can perform the join in the next step.

## Step 5: Enroll the Windows 11 device

Confirm the VM is Pro/Enterprise/Education (`winver`) and not still on-prem domain-joined (if it is, leave the domain first; see prerequisites).

1. On the VM, go to **Settings**, Accounts, **Access work or school**, **Connect**.
2. In the dialog, choose the **"Join this device to Microsoft Entra ID"** link (near the bottom under "Alternate actions"), not the email box at the top.
3. Sign in as the test user (`jdoe@yourtenant.onmicrosoft.com`). First sign-in may force a password change.
4. Confirm the organization prompt, complete the join, and reboot.
5. Sign in to Windows as the Entra user.

Verify the join and enrollment:

- On the VM, in a terminal: `dsregcmd /status`. Under Device State, **AzureAdJoined** should read **YES** (and DomainJoined NO).
- In **Access work or school**, the account shows as connected to the tenant.
- In **Intune admin**, Devices, All devices, the VM appears as an enrolled device (give it a few minutes).

## Step 6: Compliance policy (BitLocker)

1. In **Intune admin**, Devices, Compliance policies, create a **Windows 10 and later** policy named `Require-BitLocker`.
2. Under **Device Health**, set **Require BitLocker** to **Require**.
3. Assign it to your group (`IT-Staff`).
4. On the VM, sync from **Access work or school**, Info, Sync, then check the device's compliance in Intune (allow 10 to 20 minutes for evaluation).

**Watch for this:** a Windows 11 device on a TPM often auto-encrypts its drive during setup but leaves protection suspended. Intune's BitLocker check reads the drive as encrypted and reports **Compliant**, even though Control Panel shows BitLocker "off". Check the real state on the VM:

```powershell
Get-BitLockerVolume -MountPoint "C:" | Format-List VolumeStatus, ProtectionStatus, EncryptionPercentage
```

`ProtectionStatus: Off` with `VolumeStatus: FullyEncrypted` is the auto-encrypted-but-unprotected state. To demonstrate a real non-compliant to compliant transition, decrypt and then re-enable with protection on.

Decrypt (produces a genuine non-compliant state):

```powershell
Disable-BitLocker -MountPoint "C:"
# wait for VolumeStatus: FullyDecrypted, EncryptionPercentage: 0 (slow on a VM; do not reboot mid-operation)
```

Sync and confirm **Not compliant** in Intune. Then re-enable with protection:

```powershell
Enable-BitLocker -MountPoint "C:" -EncryptionMethod XtsAes256 -RecoveryPasswordProtector
# save the recovery key; wait for ProtectionStatus: On, VolumeStatus: FullyEncrypted
# if protection stays off after encrypting: Resume-BitLocker -MountPoint "C:"
```

Note: `Enable-BitLocker` fails with a "bootable media" error if an ISO is mounted in the VM's virtual DVD drive. Remove the ISO (Hyper-V settings, DVD drive, set to None) first.

Sync again and confirm **Compliant**.

## Step 7: Configuration profile (Control Panel lockdown)

1. In **Intune admin**, Devices, Configuration (profiles), create a profile. Platform: **Windows 10 and later**. Profile type: **Settings catalog** (or Templates, Administrative Templates, which has the same setting in a GPO-like tree).
2. Add the setting **Prohibit access to Control Panel and PC settings** (search "Control Panel" in the settings picker) and set it to **Enabled**.
3. Assign to your group.
4. Sync the VM and verify: in Intune the profile shows **Succeeded** against the device; on the VM, opening Control Panel or Settings is blocked with a restriction message.

This is the cloud equivalent of linking a Control Panel lockdown GPO to an OU in Active Directory.

## Step 8: Deploy an app

1. In **Intune admin**, Apps, create (add) an app. A **Microsoft Store app (new)** is simplest, no packaging. Search for something small (e.g. Company Portal).
2. Assign it to your group as **Required**.
3. Sync the VM and confirm the app installs on its own.

Reporting lag is normal: the app often installs on the device before the portal shows "Installed". The device's Start menu / installed apps list is the quickest confirmation; the portal status catches up.

## Step 9: Conditional Access (require a compliant device)

Conditional Access and security defaults are mutually exclusive. The tenant has security defaults on from creation, so disable them first: **Entra admin**, Identity, Overview, Properties, Manage security defaults, set to Disabled (reason: using Conditional Access). In production you would replace the MFA that security defaults provided with a Conditional Access MFA policy.

1. In **Entra admin**, Protection, Conditional Access, create a policy (e.g. `Require-Compliant-Device`).
2. **Users:** include your group; **exclude your admin account** so a misconfiguration cannot lock you out.
3. **Target resources:** select a cloud app (e.g. Office 365).
4. **Grant:** require the device to be marked as compliant.
5. Enable (On) and create.

Test it: sign in as the user from a non-compliant context (an incognito browser on a machine that is not the enrolled VM) to the protected app. It should be blocked ("You can't get there from here"). The same sign-in from the compliant enrolled VM is allowed. To see the policy result explicitly, open the sign-in in **Entra admin**, Monitoring, Sign-in logs, and check the Conditional Access tab (the blocked attempt shows the policy result as Failure).

When done, you can re-enable security defaults (turn the CA policy off first, since they conflict).

## Optional next: hybrid identity

The natural extension, which reconnects this lab to the on-prem Active Directory lab:

- Install **Entra Connect** to sync on-prem AD users up to the Entra tenant.
- Rejoin the device for **Hybrid Entra Join**, where an on-prem domain-joined device also registers with Entra.

This is documented as its own lab.

## Common snags

- **Auto-enrollment setting is locked behind a premium prompt:** the base Intune trial lacks Entra P1/P2. Activate the free Entra ID P2 trial the prompt offers, and assign P2 to your admin account.
- **"Join this device to Microsoft Entra ID" link is missing:** the device is still joined to an on-prem AD domain. Leave the domain (return to a workgroup), reboot, and the link reappears.
- **Device reports Compliant for BitLocker while BitLocker looks off:** the drive is auto-encrypted with protection suspended. Check `Get-BitLockerVolume`; decrypt and re-enable with protection for a true result.
- **`Enable-BitLocker` fails with a bootable-media error:** an ISO is mounted in the VM's DVD drive. Set the DVD drive to None in Hyper-V settings.
- **Conditional Access won't enable:** security defaults are still on. Disable them first (they are mutually exclusive).
- **Policy or app status is slow to appear in the portal:** normal Intune reporting lag. Sync from the device and wait; verify on the device directly in the meantime.
