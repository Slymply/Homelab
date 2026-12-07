# Homepage

[Back to main page](../../README.md)

## What it does

Homepage is a dashboard with links to all my services in one place.

## Why I run it

One bookmark gets me to everything in my lab instead of remembering IP addresses and ports.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Network mode | TODO (David): confirm bridge mode |
| What's on it | TODO (David): list the services and widgets |

## Notes and fixes log

- **Protected from the IoT VLAN.** Docker's published ports skip ufw's normal rules, so I added a DOCKER-USER rule that drops new connections arriving from the IoT interface.
- TODO (David): add your own fixes as they happen (date, problem, fix).
