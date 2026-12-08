# Mosquitto

[Back to main page](../../README.md)

## What it does

Mosquitto is an MQTT message broker. Devices and apps publish messages to it, and others subscribe to them.

## Why I run it

My main PC is tucked into a corner of my room, mounted up off the floor on a shelf, which makes the power button hard to reach. I needed a way to turn it on, shut it down, restart it or put it to sleep remotely. Home Assistant handles this in two ways. It turns the PC on with Wake-on-LAN, and it shuts it down, restarts it or puts it to sleep through HASS.Agent, an agent on the PC that talks to Home Assistant over MQTT.

[See photo of my PC Setup](../homeassistant/)

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Port | 1883 (MQTT) |
| Network mode | TODO (David): host or bridge, check with `docker ps --format 'table {{.Names}}\t{{.Ports}}'` |

## Notes and fixes log

- **Matter doesn't use MQTT.** I first thought Mosquitto was there for my Matter bulbs. It isn't. Matter is handled by the [Matter Server](../matter-server/).
- **The IoT VLAN can't reach it.** The server's firewall denies new connections from the IoT interface (ufw for host networking, the DOCKER-USER chain for bridge mode). If I ever move MQTT devices to the IoT VLAN, they will need a narrow exception for port 1883.
- **The broker should require a login.** An open broker would let anything on the network publish fake states or commands. TODO (David): confirm `allow_anonymous false` and a password file are set.
- TODO (David): add your own fixes as they happen (date, problem, fix).
