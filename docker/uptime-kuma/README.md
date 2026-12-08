# Uptime Kuma

[Back to main page](../../README.md)

## What it does

Uptime Kuma monitors my services and devices and alerts me when something goes down.

## Why I run it

I want to know a service is down before I go to use it, and I want a history of outages to help troubleshoot.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Network mode | Bridge (port 3001 published on the VM) |
| Image | `louislam/uptime-kuma:latest` |
| What I monitor | Cloudflare, Debian Server, Game Server, Gateway, Google, Home Assistant, Main Server, Omada Controller, Portainer, TrueNAS |
| Alerts sent to | Email |

![Uptime Kuma Screenshot](uptimekuma.png)

## Notes and fixes log
- **Internet drops about every two weeks, only between 1 and 5 AM** I noticed my internet connection was dropping now and then, so I watched my Cloudflare and Google monitors in Uptime Kuma for a few weeks to look for a pattern. The drops were rare, one or two every two weeks on average, and they only happened between 1:00 and 5:00 AM, never during the day. One night I stayed up and caught it as it happened. I quickly ran a traceroute from my PC to 1.1.1.1 to rule out a problem on my own network, this is where I noticed the connection drops just outside my network. Because my local network was fine and the drops only happen overnight, I believe this is an ISP issue, possibly scheduled maintenance. My next step is to contact my ISP.
- **Update Uptime Kuma** Update Uptime Kuma
