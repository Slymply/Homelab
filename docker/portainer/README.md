# Portainer

[Back to main page](../../README.md)

## What it does

Portainer is a web interface for managing my Docker containers: starting and stopping them, checking logs, and updating images.

## Why I run it

It gives me a quick visual view of every container and its status, which is handy alongside the command line.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Network mode | TODO (David): confirm bridge mode |
| Version | TODO (David): add the version |

## Notes and fixes log

- **Protected from the IoT VLAN.** Portainer can control every container, so it's one of the most sensitive services I run. Docker's published ports skip ufw's normal rules, so I added a DOCKER-USER rule that drops new connections from the IoT interface. I can see the rule working in the packet counters of `sudo iptables -L DOCKER-USER -n -v`.
- TODO (David): add your own fixes as they happen (date, problem, fix).
