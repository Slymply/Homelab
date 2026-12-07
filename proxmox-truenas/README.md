# Proxmox and TrueNAS

[Back to main page](../README.md)

## The problem I noticed

I wanted to run several servers (a Docker host, Windows lab machines, and more later) without buying a computer for each one, and I wanted one central place for storage.

TODO (David): add what first pushed you to build this, in a sentence or two.

## What I built

**Proxmox VE host (`pve1`)**

| Item | Details |
|---|---|
| RAM | 64 GB |
| Storage | `local` (ISOs and backups) and `local-lvm` (VM disks) |
| Network | Bridge `vmbr0` on my main LAN (192.168.229.0/24), connected to a trunk port on my SG2210MP switch |
| Version | TODO (David): add the version (Proxmox > Help > About) |

**VMs on it**

| VM | OS | Purpose |
|---|---|---|
| Docker host | Ubuntu Server (192.168.229.88) | Runs my [Docker services](../README.md#docker-services-ubuntu-vm), including Home Assistant and the Omada controller. Has a second NIC tagged VLAN 40 for my [IoT network](../vlans/). |
| DC01 | Windows Server 2025 | [Active Directory](../active-directory/) domain controller |
| PC01 | Windows 11 Enterprise | Domain-joined test PC |

TODO (David): add any other VMs or containers (for example, TrueNAS if it runs as a VM).

**TrueNAS**

TODO (David): add how TrueNAS runs (VM on Proxmox or its own machine), the pool layout, which shares it serves, and what you back up to it.

## How I tested it

- Downloaded ISOs straight to Proxmox with "Download from URL", which proved the host could resolve names after I fixed its DNS.
- Took snapshots at each stage of my Windows lab (clean install, domain controller promoted, PC joined) and used them as save points.
- TODO (David): add how you check backups or restore a VM, and how you test TrueNAS shares.

## Lessons learned

- **The host needs working DNS too.** Proxmox still had a stale DNS server (192.168.1.1) from an old network, so "Download from URL" failed with a name resolution error. I pointed it at my router and a public resolver.
- **Windows 11 VMs need the right settings:** CPU type `host` (the default `kvm64` caused a boot loop), OS type Windows, a TPM, and VirtIO drivers loaded during setup.
- **Snapshots are save points.** Rolling back takes seconds instead of a reinstall.
- **A VM can sit on more than one VLAN.** I added a second virtual NIC with a VLAN tag so Home Assistant could reach my IoT network, which means the Proxmox switch port has to be a trunk.

## Still to do

- Update Proxmox to a current version.
- TODO (David): anything else on your list.
