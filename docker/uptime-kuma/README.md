# Uptime Kuma

[Back to main page](../../README.md)

## What it does

Uptime Kuma monitors my services and devices and alerts me when something goes down.

## Why I run it

I want to know a service is down before I go to use it, and I want a history of outages to help troubleshoot.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Network mode | TODO (David): confirm bridge mode |
| What I monitor | TODO (David): list your monitors |
| Alerts sent to | TODO (David): how you get notified |

## Notes and fixes log

- **It can check devices on my IoT VLAN.** Containers can start connections out through the server's IoT interface, so Uptime Kuma could ping my bulbs. The bulbs can't connect back to it, because the DOCKER-USER firewall rule drops new traffic arriving from the IoT VLAN.
- TODO (David): add your own fixes as they happen (date, problem, fix).
