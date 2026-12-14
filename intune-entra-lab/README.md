# Intune / Entra ID Lab: Cloud Endpoint Management

Set up a cloud-managed Windows device from a Microsoft Intune trial: an Entra ID tenant, a Windows 11 device enrolled into Intune, and the device managed with compliance policies, a configuration profile, app deployment, and Conditional Access. It's the cloud counterpart to my on-prem Active Directory lab, so the write-up points out the parallels as they come up (Group Policy on-prem vs Intune policies in the cloud).

> Companion to my [Active Directory (on-prem) lab](../active-directory-lab/README.md): that one covers on-prem identity and management, this one covers the cloud side. The two are brought together in my [Hybrid Identity lab](../hybrid-identity-lab/README.md).

> Want to build this yourself? The step-by-step guide is in [BUILD-GUIDE.md](BUILD-GUIDE.md).

## Objective

I wanted to manage a Windows device entirely from the cloud, the way a lot of companies now do, instead of the on-prem domain approach from my Active Directory lab. The goals are the same, enroll a device, push settings, enforce security, but here it runs through Entra ID and Intune rather than a domain controller and Group Policy. I used the same Windows 11 VM so the contrast between the two approaches is direct.

## Environment

| Component | Details |
|---|---|
| Tenant | Microsoft Entra ID tenant, created via a 30-day Intune trial |
| Licensing | Intune Plan 1 trial, plus a separate Entra ID P2 trial (needed for auto-enrollment and Conditional Access) |
| Managed device | Windows 11 VM on Hyper-V (the same VM from the AD lab, un-joined from the on-prem domain for this lab) |
| Test user | `jdoe@<tenant>.onmicrosoft.com` (mirrors the jdoe user from the AD lab) |
| Admin tooling | Microsoft Intune admin center, Microsoft 365 admin center, Microsoft Entra admin center (all browser-based) |

Unlike the AD lab, there's no server to build here. Entra ID and Intune live in Microsoft's cloud, so the Windows 11 VM is just the device being managed, and everything on the admin side happens in the web portals.

## Build

### 1. Create the tenant

Signing up for the Intune free trial creates an Entra ID tenant for you and makes the signup account a Global Administrator. Set up MFA on the admin account (Intune requires it for every sign-in) and checked that the MDM authority was already set to Microsoft Intune.

![Tenant status: MDM authority set to Intune](images/02-mdm-authority.png)

### 2. Users, groups, and licenses

Created the test user `jdoe`, added her to a security group (`IT-Staff`, reused from the AD lab as the policy target), and assigned her an Intune license.

![jdoe user with an Intune license assigned](images/03-jdoe-user.png)
![IT-Staff group membership](images/04-itstaff-group.png)

### 3. Enable automatic enrollment

Configured the MDM user scope in Entra so that devices joining Entra ID automatically enroll into Intune.

![MDM auto-enrollment scope set to All](images/06-mdm-scope.png)

### 4. Enroll the Windows 11 device

This is the step everything else depends on. From the VM, I used the "Join this device to Microsoft Entra ID" option under Access work or school and signed in as jdoe.

*The join dialog, where you pick Entra ID rather than just adding an account:*
![Join this device to Microsoft Entra ID](images/07-entra-join.png)

*A confirmation of which tenant the device is about to join, a good check that you're connecting to the right place:*
![Join confirmation showing the tenant](images/08-join-confirm.png)

Because jdoe had only a temporary password, the first sign-in forced a password change before letting her in.

*First sign-in prompting for a new password:*
![First sign-in: update your password](images/11b-jdoe-first-signin.png)

*The join completed:*
![Join success](images/09-join-success.png)

I then verified the join two ways. On the device, `dsregcmd /status` is the authoritative check:

*`AzureAdJoined: YES` (and `DomainJoined: NO`) confirms it's a clean Entra join:*
![dsregcmd showing AzureAdJoined: YES](images/10-dsregcmd.png)

*And Access work or school shows the account connected to the tenant:*
![Access work or school connected](images/11-work-school-connected.png)

Finally, the device showed up in the Intune admin center as managed, which is the real proof it enrolled, not just joined.

*The VM listed as an enrolled, Intune-managed device:*
![Device enrolled in Intune](images/12-device-enrolled.png)

### 5. Compliance policy (the Intune equivalent of a security baseline)

I created a policy requiring BitLocker and assigned it to IT-Staff. The interesting part was getting a real before/after out of it, which took some digging (the full story is in Troubleshooting below).

*The policy, requiring BitLocker and assigned to IT-Staff:*
![Require-BitLocker policy and assignment](images/13-compliance-policy.png)

To create a genuine "non-compliant" starting point, I decrypted the drive on the device:

*On the VM, the drive fully decrypted with protection off, this is the "before":*
![Drive FullyDecrypted, ProtectionStatus Off](images/14b-bitlocker-decrypted.png)

*And Intune duly flagged the device as non-compliant:*
![Device Non-compliant](images/14-noncompliant.png)

Then I re-enabled BitLocker properly, with protection on, and synced again:

*On the VM, fully encrypted with protection on, the "after":*
![Drive FullyEncrypted, ProtectionStatus On](images/15b-bitlocker-encrypted.png)

*Intune flipped the device to compliant:*
![Device Compliant](images/15-compliant.png)

*The per-policy view confirms it was the Require-BitLocker policy specifically that passed:*
![Per-policy compliance: Require-BitLocker Compliant](images/16-compliant-perpolicy.png)

### 6. Configuration profile (the Intune equivalent of a GPO)

Made a configuration profile that blocks Control Panel and Settings, assigned to IT-Staff. It's the same lockdown I did as a GPO in the AD lab, just done from the cloud instead.

*The profile with the Control Panel restriction enabled and assigned to IT-Staff:*
![Configuration profile settings and assignment](images/17-config-profile.png)

*Intune reports the profile applied successfully to the device:*
![Profile succeeded on the device](images/18-profile-succeeded.png)

*And on the VM, jdoe gets blocked when she tries to open Control Panel, the on-device proof it actually took effect:*
![Control Panel blocked on the device](images/19-controlpanel-blocked.png)

> In the AD lab this was a GPO linked to an OU, checked with `gpresult`. Here it's an Intune profile assigned to an Entra group, checked in the portal and on the device. Same end result, reached a different way.

### 7. Deploy an app

Added a Microsoft Store app and assigned it as Required to IT-Staff, so it would push to the device with no action needed on the endpoint itself.

*The app set to Required and assigned to IT-Staff:*
![App assigned as Required](images/20-app-assigned.png)

*Intune reports it installed on the device:*
![App installed status](images/21-app-installed-portal.png)

*And it's there on the VM, having installed itself without anyone touching the machine:*
![App present on the device](images/22-app-on-device.png)

### 8. Conditional Access (require a compliant device)

Set up a Conditional Access policy that requires a compliant device to reach Office 365, assigned to IT-Staff with my admin account excluded so I couldn't lock myself out.

*The policy: require a compliant device, targeting Office 365, admin excluded as a safeguard:*
![Conditional Access policy details](images/23-ca-policy.png)

Then I tested it. Signing in as jdoe from a non-compliant machine (an incognito browser on my host, not the enrolled VM) got stopped cold:

*The block the user sees, which spells out that only compliant devices are allowed:*
![Access blocked from a non-compliant device](images/24-ca-blocked.png)

The sign-in logs tell the same story from the admin side, with both outcomes in one view:

*jdoe allowed from the compliant VM, blocked from the non-compliant host:*
![Sign-in logs: allowed from VM, blocked from host](images/25-signin-logs.png)

*And drilling into the blocked sign-in names the policy that stopped it:*
![Sign-in detail: Require-Compliant-Device = Failure](images/26-ca-failure-detail.png)

## Issues and Troubleshooting

### The Intune Plan 1 trial did not include Entra premium

**Symptom:** the automatic MDM enrollment setting (and later Conditional Access) was locked behind a premium license prompt.

**Cause:** the standalone Intune Plan 1 trial does not include Entra ID P1/P2. Those features require Entra premium.

**Resolution:** activated the free Entra ID P2 trial separately and assigned P2 to the admin account. Auto-enrollment and Conditional Access then became available.

### The device would not Entra-join (the join link was missing)

**Symptom:** the "Join this device to Microsoft Entra ID" link did not appear in the work-or-school connect dialog.

**Cause:** the Windows 11 VM was still joined to the on-prem `lab.local` domain from the Active Directory lab. Windows hides the standard Entra join option on a device already joined to an AD domain.

**Resolution:** left the on-prem domain (returned the VM to a workgroup, after confirming a local admin account for re-entry), rebooted, and the Entra join link reappeared. Planned to rejoin for a hybrid-join scenario in a later lab, now my [Hybrid Identity lab](../hybrid-identity-lab/README.md).

### BitLocker reported Compliant while appearing off

**Symptom:** the device reported Compliant for the Require-BitLocker policy even though BitLocker looked off in Control Panel, so there was no Non-compliant "before" to show.

**Cause:** `Get-BitLockerVolume` revealed the drive was `FullyEncrypted` but with `ProtectionStatus: Off`. Windows 11 on a TPM had auto-encrypted the drive during setup ("device encryption") but left the protector suspended. Intune's BitLocker check keys off the encryption state, so it read as compliant.

**Resolution:** decrypted the drive to create a true Non-compliant state, then re-enabled BitLocker with protection on. A secondary snag: BitLocker refused to configure the TPM protector while an ISO was mounted in the VM's virtual DVD drive, so the ISO had to be removed first.

### Security defaults blocked Conditional Access

**Symptom:** the portal would not let the Conditional Access policy be enabled.

**Cause:** security defaults and Conditional Access are mutually exclusive. The tenant had security defaults on from creation.

**Resolution:** disabled security defaults to enable Conditional Access. In production, the MFA enforcement that security defaults provided would be reintroduced through a Conditional Access policy.

### Reporting lag in the portal

App install and compliance status took noticeably longer to appear in the admin center than the changes took on the device. The device would show an app installed or a policy applied before the portal caught up. This is normal Intune reporting latency, not a failure; syncing from the device and waiting resolved it.

## Lessons Learned

- On-prem and cloud management turned out to be the same ideas in different tools. A GPO linked to an OU and an Intune profile assigned to a group do the same job. Doing both back to back made that click.
- Licensing gates features in ways that aren't obvious. Auto-enrollment and Conditional Access are Entra premium features, not Intune ones, so the base Intune trial wasn't enough on its own.
- A device's existing state limits what you can do to it. The leftover on-prem domain join quietly blocked the Entra join, with no error explaining why. Knowing the difference between domain-joined, workgroup, and Entra-joined saved me there.
- "Encrypted" and "protected" aren't the same thing for BitLocker. The drive can be fully encrypted with protection switched off, which still reads as compliant but isn't BitLocker actually protecting the device.
- Conditional Access ties the device work and the identity work together. Requiring a compliant device before letting someone in leans directly on the compliance policy from earlier in the lab.
- Kept credentials clean throughout: admin sign-in, MFA setup, and billing details stayed out of the write-up and were redacted from screenshots.

## Skills Practiced

- Provisioning an Entra ID tenant and an Intune environment
- Securing an admin account with MFA and understanding Global Admin vs least-privilege roles
- Entra users, groups, and license assignment
- Entra device join and automatic MDM enrollment
- Intune compliance policies, configuration profiles, and app deployment
- Conditional Access policy creation and enforcement testing
- Reading Entra sign-in logs to verify policy evaluation
- Mapping on-prem Group Policy concepts to cloud Intune management
