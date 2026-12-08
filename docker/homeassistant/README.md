# Home Assistant

[Back to main page](../../README.md)

## What it does

Home Assistant is my smart home hub. It controls my Govee bulbs (over Matter, on my IoT VLAN) and my main PC, and I can reach it remotely through Home Assistant Cloud (Nabu Casa).

## Why I run it

It keeps my smart devices under local control from one place, so I don't need a separate app for each brand. It's also what made my [VLAN project](../../vlans/) work: Home Assistant has a leg on both the main LAN and the IoT VLAN, so it can control the bulbs while the bulbs can't reach the rest of my network.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox), host networking |
| Main LAN | ens18, 192.168.229.88 |
| IoT VLAN 40 | ens19, 192.168.40.2 |
| Related containers | [Matter Server](../matter-server/), [Mosquitto](../mosquitto/) |

**PC control:** I have my main pc currently tucked into the corner of my room, suspended in the air, which makes it difficult to physically reach the power button. I needed a way to remotely turn my pc on, off, restart, or sleep. I've decided to give Home Assistant the function to do just this through an agent on the PC that talks to Home Assistant over MQTT. Agent is HASS.agent

## Notes and fixes log

- **Only ens18 showed under network adapters.** Auto configure only picks the adapter with the default route, and my IoT leg deliberately has no gateway. Fix: Settings > System > Network, untick Auto configure, tick ens18 and ens19 only, save, then restart Home Assistant.
- **Restart the container after adding a NIC.** Home Assistant reads its adapters at start-up, so a new interface doesn't appear until a restart.
- **Wake-on-LAN needs the same VLAN.** It's a broadcast, and broadcasts don't cross VLANs. It works because Home Assistant and my PC are both on the main LAN.
- **Home Assistant advertises all its addresses over mDNS,** including its main LAN address on the IoT VLAN. Harmless here, because the router blocks IoT to LAN anyway.
- TODO (David): add your own fixes as they happen (date, problem, fix).
