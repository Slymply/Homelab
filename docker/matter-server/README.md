# Matter Server

[Back to main page](../../README.md)

## What it does

The Matter Server container lets Home Assistant talk to Matter devices. In my house, that's my Govee bulbs.

## Why I run it

Matter gives me local control of the bulbs without depending on the vendor's cloud. Home Assistant's Matter integration needs this server to handle the Matter protocol.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox), alongside [Home Assistant](../homeassistant/) |
| Network mode | Host (needed so it can use the VM's IoT interface and IPv6 link-local addresses directly) |
| Devices | Govee bulbs on IoT VLAN 40 |
| Image | `ghcr.io/matter-js/matterjs-server:stable` |

## Notes and fixes log

- **My bulbs use Matter, not the Govee LAN API.** I first watched UDP ports 4001 to 4003 with tcpdump and saw nothing from the bulbs, even though Home Assistant still controlled the test bulb. Capturing `udp port 5540 or udp port 5353` on the IoT interface showed the real traffic: Matter over IPv6 link-local addresses.
- **Matter works on my IoT VLAN even with IPv6 off on the router.** Every interface gets an IPv6 link-local (fe80::) address automatically, and that works within the VLAN without any router.
- **No extra firewall rule needed.** The bulb listens on UDP 5540, and Home Assistant connects from a random high port. Since Home Assistant starts the session, the server's stateful firewall lets the bulb's replies back in.
