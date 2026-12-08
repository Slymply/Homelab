# Proxmox and TrueNAS

[Back to main page](../README.md)

## The problem I noticed

 This is where it all started. I didn't build Proxmox and TrueNAS to solve a problem of my own. I built them to solve one for my family. A few years ago, my sister got married and needed a safe place to store all her wedding photos. At the time, all I had was my main PC. After some research, I decided to build a NAS. I put together a server from old PC parts, installed Proxmox as the hypervisor, and made TrueNAS the first VM I spun up.

## What I built

**Proxmox VE host (`pve1`)**

| Item | Details |
|---|---|
| RAM | 64 GB |
| Storage | `local` (ISOs and backups) and `local-lvm` (VM disks) |
| Network | Bridge `vmbr0` on my main LAN (192.168.229.0/24), connected to a trunk port on my SG2210MP switch |
| Version | Virtual Environment 7.3-3 |

**VMs on it**

| VM | OS | Purpose |
|---|---|---|
| 100 (TrueNAS)| TrueNAS | Network attached server where I store large files, photos, backups, files from other VMs |
| 101 (Ubuntu) | Ubuntu Server | Runs my [Docker services](../README.md#docker-services-ubuntu-vm), including Home Assistant and the Omada controller. |
| 102 (DC01) | Windows Server 2025 | [Active Directory](../active-directory/) domain controller |
| 103 (PC01) | Windows 11 Enterprise | Domain-joined test PC |

![Proxmox Screenshot](proxmox.png)

## Lessons learned

- **Windows 11 VMs need the right settings:** CPU type `host` (the default `kvm64` caused a boot loop), OS type Windows, a TPM, and VirtIO drivers loaded during setup.
- **Snapshots are save points.** Rolling back takes seconds instead of a reinstall.
- **A VM can sit on more than one VLAN.** I added a second virtual NIC with a VLAN tag so Home Assistant could reach my IoT network, which means the Proxmox switch port has to be a trunk.

## Still to do

- Update Proxmox to a current version.
