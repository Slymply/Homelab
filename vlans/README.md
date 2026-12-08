# VLAN segmentation (IoT and Guest)

[Back to main page](../README.md)

## The problem I noticed

Everything in my house sat on one flat network: my PC, my NAS, my Proxmox server, and a pile of cheap smart devices like Govee bulbs and an Nvidia Shield running IPTV apps. If any one of those smart devices got compromised, it could reach everything else. I wanted the untrusted devices on their own networks, while Home Assistant could still control them.

## What I built

**Network layout**

| Network | VLAN | Subnet | Gateway | What lives there |
|---|---|---|---|---|
| Default (main LAN) | 1 (untagged) | 192.168.229.0/24 | 192.168.229.1 | PCs, NAS, Proxmox, servers |
| Guest | 30 | 192.168.30.0/24 | 192.168.30.1 | Guest Wi-Fi, Nvidia Shield |
| IoT | 40 | 192.168.40.0/24 | 192.168.40.1 | Govee bulbs (Matter) |

I kept a simple pattern: the VLAN ID matches the third octet of the subnet.

**Hardware:** TP-Link Omada ER707-M2 router, SG2210MP switch, ES208GP switch, Omada access points, all managed from my Omada controller. The ER707-M2 has one cable to my ISP and one 2.5G cable to the SG2210MP. That single trunk carries VLANs 1, 30 and 40, and the router has a gateway address on each one. When I created the IoT VLAN, I only selected that uplink port on the router.

**Wi-Fi.** The IoT VLAN has its own 2.4 GHz WPA2 SSID. I left IPv6 off on the IoT network so my IPv4 block rules can't be bypassed over IPv6.

**Gateway ACLs (stateful).** I added deny and permit rules on the gateway:

- Allow guests to TVs
- Block Guest to LAN
- Block IoT to Guest
- Block Guest to IoT
- Block Guest to LAN

![ACL Screenshot](ACLs.png)

Because the rules are stateful, my main LAN can still start connections into IoT and Guest (for example, my PC reaching a bulb), but the untrusted side can only reply.

**Home Assistant on both networks.** My Home Assistant server is an Ubuntu VM on Proxmox. I gave it a second virtual NIC tagged VLAN 40, so it has one leg on each network:

| Interface | Address | Network |
|---|---|---|
| ens18 | 192.168.229.88 | Main LAN |
| ens19 | 192.168.40.2/24, no gateway | IoT |

With some help from Claude I configured ens19 with a separate netplan file and no default gateway, so the server keeps a single default route on the main LAN. Home Assistant talks to the bulbs directly over VLAN 40, so that traffic never touches the router.

A dual-homed server is a possible path around the router's ACLs, so I firewalled it:

- ufw: allow everything in on ens18 from the main LAN, deny everything in on ens19.
- DOCKER-USER chain in `/etc/ufw/after.rules`: allow established traffic from ens19, drop anything new from ens19. This matters because Docker's published ports skip ufw's normal rules, so ufw alone would not protect my bridge-mode containers (Portainer, Uptime Kuma, Homepage).

**Nvidia Shield:** I would like to secure my NVIDIA Shield. The problem is that the Shield is wired, and it shares an unmanaged switch with my main PC. An unmanaged switch delivers traffic between the two directly, so no VLAN setting can isolate them. My plan is to replace it with an Omada ES208GP that my controller manages:

| ES208GP port | Device | Native network | Tagged | Type |
|---|---|---|---|---|
| Uplink | SG2210MP | Default | Guest | Trunk |
| PC port | Main PC | Default | Block All | Access |
| Shield port | Nvidia Shield | Guest | Block All | Access |

The Shield would now get a 192.168.30.x address, and the switch port decides the VLAN, not the device.


## Still to do

- Change end-device ports (like my Debian server's port) from trunk to access, and disable unused ports.
- Prune trunks to only the VLANs each link needs (for example, the Proxmox port only needs VLANs 1 and 40).
- Remove the leftover ufw rule for UDP 4002, which was for the Govee LAN API my bulbs don't use.
- TODO (David): decide what to do with my two Govee light strips. They are controlled by SignalRGB on my PC, so moving them to VLAN 40 needs a narrow ACL exception or a move to Home Assistant control.
