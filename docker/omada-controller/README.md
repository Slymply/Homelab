# Omada Controller

[Back to main page](../../README.md)

## What it does

The Omada software controller manages all my TP-Link Omada network gear from one dashboard: the ER707-M2 router, the SG2210MP and ES208GP switches, and my access points. VLANs, Wi-Fi networks, gateway ACLs, switch port profiles and DHCP reservations are all set here and pushed to the devices.

## Why I run it

Without a controller, every switch and access point has to be configured one at a time on its own web page. With the controller, I create a VLAN once and every device gets it, and I can see the whole network (topology, clients, ports) in one place. My devices keep running their last config if the controller goes down. I just can't change anything until it's back.

| Item | Details |
|---|---|
| Runs on | Docker on my Ubuntu VM (Proxmox) |
| Network mode | TODO (David): confirm host networking |
| Image and version | TODO (David): add the image name and controller version |

## Notes and fixes log

- **Fixed IPs for servers.** My DHCP range covers the whole subnet, so I give servers a fixed-IP reservation in Omada (Clients > Config > Use Fixed IP Address), for example DC01 at 192.168.229.11.
- **VLAN wizard: selected ports become access ports.** Selecting a switch port in the VLAN wizard makes it an access port for that VLAN. Unselected ports stay trunks. Selecting everything would have put my router uplink on the IoT VLAN only.
- **Access or Trunk is worked out, not set.** Omada shows a port as Access when it only allows its native network (Tagged Networks = Block All). Anything else shows as Trunk.
- **Never change the native network on AP or Proxmox ports.** The APs and this controller's host talk to each other untagged on the main LAN. Moving them would cut them off from the controller.
- **Easy Managed switches** (like the ES208GP) need Easy Managed switch support turned on for the site before they can be adopted.
- TODO (David): add your own fixes as they happen (date, problem, fix).
