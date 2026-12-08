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
| Network mode | Bridge (its own Docker network, port 1883 published on the VM) |
| Image | `eclipse-mosquitto:2` |

## Notes and fixes log

- **The broker should require a login.** An open broker would let anything on the network publish fake states or commands.
