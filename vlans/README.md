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

**Hardware:** TP-Link Omada ER707-M2 router, SG2210MP switch, ES208GP switch, Omada access points, all managed from my Omada controller.

**Router-on-a-stick.** The ER707-M2 has one cable to my ISP and one 2.5G cable to the SG2210MP. That single trunk carries VLANs 1, 30 and 40, and the router has a gateway address on each one. When I created the IoT VLAN, I only selected that uplink port on the router.

**Wi-Fi.** The IoT VLAN has its own 2.4 GHz WPA2 SSID. I left IPv6 off on the IoT network so my IPv4 block rules can't be bypassed over IPv6.

**Gateway ACLs (stateful).** VLANs only separate traffic at Layer 2. The router will happily route between them until you tell it not to, so I added deny rules on the gateway:

- Block IoT to LAN
- Block IoT to Guest
- Block Guest to LAN
- TODO (David): confirm whether "Block Guest to IoT" is also in place

Because the rules are stateful, my main LAN can still start connections into IoT and Guest (for example, my PC reaching a bulb), but the untrusted side can only reply.

**Home Assistant on both networks.** My Home Assistant server is an Ubuntu VM on Proxmox. I gave it a second virtual NIC tagged VLAN 40, so it has one leg on each network:

| Interface | Address | Network |
|---|---|---|
| ens18 | 192.168.229.88 | Main LAN |
| ens19 | 192.168.40.2/24, no gateway | IoT |

I configured ens19 with a separate netplan file and no default gateway, so the server keeps a single default route on the main LAN. Home Assistant talks to the bulbs directly over VLAN 40, so that traffic never touches the router.

**Locking down the server's IoT leg.** A dual-homed server is a possible path around the router's ACLs, so I firewalled it:

- ufw: allow everything in on ens18 from the main LAN, deny everything in on ens19.
- DOCKER-USER chain in `/etc/ufw/after.rules`: allow established traffic from ens19, drop anything new from ens19. This matters because Docker's published ports skip ufw's normal rules, so ufw alone would not protect my bridge-mode containers (Portainer, Uptime Kuma, Homepage).

**Moving the Nvidia Shield to Guest.** The Shield is wired, and it shared an unmanaged switch with my main PC. An unmanaged switch delivers traffic between the two directly, so no VLAN setting could isolate them. I replaced it with an Omada ES208GP that my controller manages:

| ES208GP port | Device | Native network | Tagged | Type |
|---|---|---|---|---|
| Uplink | SG2210MP | Default | Guest | Trunk |
| PC port | Main PC | Default | Block All | Access |
| Shield port | Nvidia Shield | Guest | Block All | Access |

The Shield now gets a 192.168.30.x address, and the switch port decides the VLAN, not the device.

TODO (David): confirm the exact ES208GP port numbers, and add a network diagram image.

## How I tested it

- **Server leg:** `ip -br addr show ens19` showed `UP 192.168.40.2/24`, and `ip route` showed one default route on ens18 plus `192.168.40.0/24 dev ens19`.
- **Firewall:** `sudo iptables -L DOCKER-USER -n -v` showed the chain live, with packet counters on each rule.
- **Packet capture:** I moved one test bulb first and ran `tcpdump` on ens19. The capture showed the bulb (port 5540) and Home Assistant talking Matter over IPv6 link-local addresses, plus mDNS on VLAN 40.
- **Function:** after moving all the bulbs, Home Assistant still controls them locally and remotely.
- **Switch ports:** checked in Omada that each port shows the right type (Trunk or Access) and native network.
- TODO (David): record the before/after isolation ping results (for example, a phone on the IoT SSID pinging 192.168.229.19 before and after the ACLs).

## Lessons learned

- **A VLAN is not a security boundary by itself.** VLANs split broadcast domains. The ACLs at the routing point do the enforcing.
- **Trunks are needed even with one switch.** The router, the APs and Proxmox are VLAN-aware, so their ports must carry tagged VLANs. End devices get access ports.
- **Stateful rules only block the side that starts the connection.** "IoT to Guest" does not stop "Guest to IoT", so each direction needs its own rule.
- **Rule order matters.** In ufw I first put the blanket deny above my allow rule, so the allow never matched. Exceptions go above the blanket deny, because the first match wins.
- **Turning on ufw can lock you out of your own services.** I added the "trust main LAN" rule right after enabling it.
- **Check what protocol your devices really use.** I planned around the Govee LAN API (UDP 4001 to 4003), but tcpdump showed my bulbs actually use Matter over IPv6 link-local. That changed which firewall rules I needed.
- **Small typos break networking.** I typed `192.168.40.24` instead of `192.168.40.2/24` in netplan. `netplan try` (with automatic rollback) is the safe way to apply changes over SSH.
- **Unmanaged switches defeat VLANs.** Devices behind one share a segment no matter what the upstream port says.

## Still to do

- Change end-device ports (like my Debian server's port) from trunk to access, and disable unused ports.
- Prune trunks to only the VLANs each link needs (for example, the Proxmox port only needs VLANs 1 and 40).
- Remove the leftover ufw rule for UDP 4002, which was for the Govee LAN API my bulbs don't use.
- TODO (David): decide what to do with my two Govee light strips. They are controlled by SignalRGB on my PC, so moving them to VLAN 40 needs a narrow ACL exception or a move to Home Assistant control.
