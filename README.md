# Multi-Branch Enterprise Network (Cisco Packet Tracer)

A four-site enterprise network designed and implemented in **Cisco Packet Tracer**: a Kuala Lumpur headquarters and three remote branches (Penang, Malacca and Johor Bahru) joined by WAN links and OSPF.

The design uses VLAN segmentation with VLSM addressing, redundancy (EtherChannel and HSRP), wireless, IPv6, IoT, a server farm, and Layer 2 security hardening, and every feature was verified with ping and traceroute tests.

---

## Topology at a glance

| Site | Role | Departments / purpose (VLAN) |
|---|---|---|
| **Kuala Lumpur (HQ)** | Hub: three WAN links to the branches | Management (10), HR (20), Design (30) |
| **Penang** | Branch with wireless and IoT | Finance (40), R&D (50), Delivery (60), Wireless (10), Management/WLC (99) |
| **Malacca** | Branch | Management (10), Development (70) |
| **Johor Bahru (JB)** | Branch with redundant routers and server farm | Server farm (80), Wireless (85), IT (90), IoT (95) |

All sites use VLAN 99 as the native VLAN and VLAN 999 (blackhole) for unused switch ports.

![Network topology](screenshots/topology.png)

### Branch details

| Kuala Lumpur (HQ) | Penang |
|---|---|
| ![KL](screenshots/kl.png) | ![Penang](screenshots/penang.png) |

| Malacca | Johor Bahru |
|---|---|
| ![Malacca](screenshots/malacca.png) | ![JB](screenshots/jb.png) |

### WAN core
![WAN core](screenshots/wan-core.png)

## Technologies implemented

**Switching**
- VLANs, access ports and 802.1Q trunks
- LACP EtherChannel between switches
- PVST+ spanning tree

**Routing and redundancy**
- Router-on-a-Stick inter-VLAN routing
- OSPF between all four sites (OSPFv3 for IPv6 in JB)
- Default static routes on the branch routers as a backup path
- HSRP first-hop redundancy for IPv4 and IPv6 (JB)

**Addressing services**
- DHCPv4 and DHCPv6, dual-stack IPv4/IPv6 addressing

**Wireless and IoT**
- Wireless LAN controllers (Penang, JB) with WPA2 (AES)
- IoT devices with a registration server and automation conditions

**Server farm (JB)**
- DNS, HTTP, FTP, TFTP, e-mail (SMTP/POP3), NTP and DHCP servers

**Security**
- Basic device hardening: hostnames, encrypted passwords, console/VTY authentication and login banners
- Layer 2 protection: port security, BPDU Guard and PortFast, DTP/VLAN-hopping mitigation, DHCP snooping
- Attack and mitigation testing: MAC flooding, VLAN hopping and DHCP spoofing

**Recommended next steps**
- IDPS, Network Access Control (NAC) and VPN

## WAN and routing

The KL headquarters router connects to each branch over a serial link:

| KL interface | KL address | Branch |
|---|---|---|
| Serial0/2/0 | 200.100.10.1 | Malacca |
| Serial0/3/1 | 200.100.10.5 | Johor Bahru |
| Serial0/3/0 | 200.100.10.9 | Penang |

OSPF adjacencies from the HQ router to all three branches reach the **FULL** state, and the branch networks appear as OSPF routes on the HQ router. Branch routers also carry a default static route pointing to the HQ.

Detailed address tables are in [`ip-addressing.md`](ip-addressing.md).

## Files

| File | Description |
|---|---|
| `four-branch-network.pkt` | The Packet Tracer project file |
| `ip-addressing.md` | VLAN, subnet and WAN addressing tables |

## How to open

1. Install **Cisco Packet Tracer** (free from Cisco Networking Academy).
2. Open `four-branch-network.pkt` with `File > Open`.
3. Use the Command Line Interface of each device to inspect its configuration (`show running-config`, `show ip route`, `show vlan brief`).

> Note: this project is an academic lab exercise. Passwords inside the file are for demonstration only.
