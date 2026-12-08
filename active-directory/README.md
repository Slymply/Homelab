# Active Directory domain

[Back to main page](../README.md)

## The problem I noticed

Help desk job postings ask for Active Directory again and again: password resets, account unlocks, new hires, leavers and group access. I use Windows every day, but I had never run a domain. I wanted to practise those tickets on a real domain controller instead of only reading about them.

## What I built

A small Windows domain running as two VMs on my Proxmox host.

| Item | Details |
|---|---|
| DC01 | Windows Server 2025 (evaluation), AD DS + DNS, static IP 192.168.229.11 with a matching reservation in Omada |
| PC01 | Windows 11 Enterprise (evaluation), joined to the domain, DNS pointed at DC01 |
| Domain | `homelab.internal` (NetBIOS name HOMELAB) |

**Steps I took**

1. Created both VMs in Proxmox (UEFI, TPM 2.0, VirtIO disk and network drivers).
2. Gave DC01 a static IP and pointed its DNS at itself, then renamed it before promoting it.
3. Promoted DC01 as a new forest with DNS, and added DNS forwarders so domain PCs can still resolve internet names.
4. Pointed PC01's DNS at DC01, tested with `ping homelab.internal`, then joined it to the domain.
5. Built a small company structure:
   - OUs for staff by department, plus a "Disabled" OU for leavers
   - Security groups (for example, "Sales Team") used to grant access, never individual users
   - Test user accounts for each department
   - An account lockout policy in the Default Domain Policy (5 bad attempts)
   - A shared folder where both the share and NTFS permissions only allow the Sales group

I chose `.internal` instead of `.local` because `.local` clashes with mDNS, which Home Assistant uses on my network.

![OU List Screenshot](OU-list.png)
(I've blacked out last names because these are real people)

## How I tested it

I had Claude generate me common Tier 1 drills. I worked through these drill tickets in Active Directory Users and Computers, and checked each fix by signing in on PC01:

| Drill | What I did | How I checked it |
|---|---|---|
| Forgot password | Reset with "must change at next logon" | Signed in on PC01, Windows forced a new password |
| Locked out | Triggered the lockout with 5 bad passwords, then unlocked the account | User signed in with the correct password |
| New hire | Created the user in the right OU and added them to the department group | Signed in and opened the department share |
| Employee left | Disabled the account, moved it to the Disabled OU, added a description | Sign-in failed with "account has been disabled" |
| Can't see a folder | Added the user to the right group | Shared folder opened after signing out and back in |
| Who has access? | Checked a group's Members tab and a user's Member Of tab | Compared group memberships |

I wrote a short ticket note for each drill (issue, what I checked, action, result).

## Lessons learned

- **DNS is everything in AD.** PCs find the domain through DNS, so the PC must point at the domain controller before it can join. The domain controller points at itself, never at a public DNS server.
- **Disable, don't delete.** A disabled account can come back if the person returns or a manager needs their files.
- **Group changes apply at the next sign-in.** Apparently "you added me but it still doesn't work" is common.
- **Find the cause of a lockout.** An old password saved on a phone or a mapped drive will just lock the account again.
- **OUs are protected from accidental deletion by default.** I hit an "insufficient permissions" error deleting one I made by mistake. The fix was turning on Advanced Features and unticking the protection on the Object tab.
- **Proxmox gotchas for Windows 11:** Had Claude help me through this. Forgot to change a few settings. The CPU type when creating my VMs. The CPU type must be `host` (the default `kvm64` caused a boot loop), the OS type must be Windows, and on my older Proxmox version the EFI disk needed pre-enrolled keys turned off. I also had to add the VirtIO driver CD by hand.
- **Avoid symbols in passwords when typing through the Proxmox console.** It can send the wrong character.

## Next

- Practise the same drills in PowerShell.
- Windows troubleshooting drills: mapped drives and printers by Group Policy, Event Viewer, `ipconfig`, `gpupdate`.
