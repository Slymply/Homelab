# Mosquitto

[Back to main page](../../README.md)

## What it does

Mosquitto is an MQTT message broker. Devices and apps publish messages to it, and others subscribe to them.

## Why I run it

Home Assistant uses it for integrations that speak MQTT. The main one for me is PC control: an agent on my Windows PC listens for shutdown, sleep and restart commands from Home Assistant through Mosquitto. (Power on uses Wake-on-LAN instead, because a PC that's off can't listen to MQTT.)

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
