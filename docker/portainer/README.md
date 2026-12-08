# Portainer

[Back to main page](../../README.md)

## What it does

Portainer is a web interface for managing my Docker containers: starting and stopping them, checking logs, and updating images.

## Why I run it

It gives me a quick visual view of every container and its status, which is handy alongside the command line.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Network mode | Bridge (Docker's default bridge network, ports 8000 and 9000 published on the VM) |
| Image | `portainer/portainer-ce:2.20.3` (Community Edition) |

## Notes and fixes log

- **Protected from the IoT VLAN.** Portainer can control every container, so it's one of the most sensitive services I run. Docker's published ports skip ufw's normal rules, so I added a DOCKER-USER rule that drops new connections from the IoT interface.
