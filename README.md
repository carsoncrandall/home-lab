# Home Lab

A set of hands-on labs building and documenting IT and cybersecurity skills, from a workstation up through on-prem Active Directory, cloud endpoint management, and hybrid identity. Each lab has a past-tense write-up (README) and, where relevant, a reproducible build guide.

## Labs

| Lab | What it covers |
|---|---|
| [Dual-boot workstation](dual-boot-mint) | Setting up a Linux Mint and Windows dual-boot workstation as the lab's daily driver. |
| [Splunk SOC](splunk-soc-lab) | Standing up a home security operations setup with Splunk for log collection and detection. |
| [Active Directory](active-directory-lab) | An on-prem `lab.local` domain on Windows Server Core under Hyper-V, with DNS, OUs, Group Policy, and RSAT management. |
| [Intune / Entra ID](intune-entra-lab) | Cloud endpoint management: enrolling a Windows 11 client into Intune, with compliance and configuration policies in Microsoft Entra ID. |
| [Hybrid Identity](hybrid-identity-lab) | Connecting the on-prem AD domain to Entra ID with Cloud Sync, so an on-prem account signs in to the cloud with its on-prem password. |

## How the identity labs connect

The last three labs form one story. The **Active Directory** lab builds the on-prem side. The **Intune / Entra ID** lab builds the cloud side. The **Hybrid Identity** lab joins them, syncing on-prem users up to Entra with password hash sync, so a single account works across both.
