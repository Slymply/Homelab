# David's Home Lab

I'm a service consultant in Windsor-Essex making the move into IT, and this lab is where I learn by doing.

My personal home lab runs Proxmox, TrueNAS, Active Directory, Omada VLANs, Home Assistant and a stack of Docker services, all in my house. I also practise Microsoft 365 administration in a trial tenant.

## Why this repo exists

Each project has a write-up covering the problem I noticed, what I built to solve it, how I tested it, and what I learned. If you're an employer, that's the best way to see how I think and troubleshoot.

I use it to track what's running, record configuration changes, keep my network and IP plan current, and write down fixes so the next time something breaks, I already have the answer.

![Homelab Photo](server.jpg)

## How it started

My lab began with a favour for family. When my sister got married, she needed a safe place to keep her wedding photos, so I built a server from old PC parts, installed Proxmox, and ran TrueNAS as my first VM. It has grown from there. [Read the full story](proxmox-truenas/).

## Projects

| Project | What it covers |
|---|---|
| [VLAN segmentation](vlans/) | IoT and Guest VLANs on Omada, gateway ACLs, trunk vs access ports |
| [Active Directory domain](active-directory/) | Windows Server 2025 DC, domain-joined Win 11 client, OUs, groups, GPOs |
| [Microsoft 365 tenant (practice)](m365/) | Business Premium trial tenant set up for hands-on practice: users and licences, MFA, shared mailboxes, offboarding, sign-in logs |
| [Proxmox and TrueNAS](proxmox-truenas/) | Virtualization host and network storage |

## Docker services (Ubuntu VM)

| Service | What it does |
|---|---|
| [Omada Controller](docker/omada-controller/) | Manages my TP-Link router, switches and access points from one dashboard |
| [Home Assistant](docker/homeassistant/) | Smart home hub, controlling devices on the IoT VLAN |
| [Matter Server](docker/matter-server/) | Lets Home Assistant talk to Matter devices (my Govee bulbs) |
| [Mosquitto](docker/mosquitto/) | MQTT message broker for Home Assistant integrations, such as PC power control |
| [Uptime Kuma](docker/uptime-kuma/) | Monitors my services and alerts me when something goes down |
| [Homepage](docker/homepage/) | Dashboard linking all my services in one place |
| [Portainer](docker/portainer/) | Web interface for managing my Docker containers |

## Hardware

- **Router:** TP-Link Omada ER707-M2
- **Switches:** Omada SG2210MP, ES208GP
- **Server:** Proxmox VE host (64 GB RAM)

## Certifications

- CompTIA A+
- CompTIA Network+ (in progress)

*Passwords, keys and public addresses are left out on purpose.*
