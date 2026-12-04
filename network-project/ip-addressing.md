# IP Addressing Plan

All LAN subnets use the mask `255.255.255.240` (/28). VLAN 99 is the native VLAN and VLAN 999 is the blackhole VLAN for unused ports; neither carries an IP address.

## Kuala Lumpur (HQ)

| Department | VLAN | Network | Valid host range | Broadcast |
|---|---|---|---|---|
| Management | 10 | 192.168.10.0/28 | 192.168.10.1 - .14 | 192.168.10.15 |
| HR | 20 | 192.168.10.16/28 | 192.168.10.17 - .30 | 192.168.10.31 |
| Design | 30 | 192.168.10.32/28 | 192.168.10.33 - .46 | 192.168.10.47 |

Inter-VLAN routing: Router-on-a-Stick on the HQ router. Switches are linked to the core switch with LACP EtherChannel trunks.

## Penang

| Department | VLAN | Network | Valid host range | Broadcast |
|---|---|---|---|---|
| Finance | 40 | 192.168.20.0/28 | 192.168.20.1 - .14 | 192.168.20.15 |
| R&D | 50 | 192.168.20.16/28 | 192.168.20.17 - .30 | 192.168.20.31 |
| Delivery | 60 | 192.168.20.32/28 | 192.168.20.33 - .46 | 192.168.20.47 |
| Management / WLC | 99 | 192.168.20.48/28 | 192.168.20.49 - .62 | 192.168.20.63 |
| Wireless devices | 10 | 192.168.20.64/28 | 192.168.20.65 - .78 | 192.168.20.79 |

Services: DHCPv4, wireless LAN controller with a WPA2 WLAN, IPv6/DHCPv6 and IoT.

## Malacca

| Department | VLAN | Network | Valid host range | Broadcast |
|---|---|---|---|---|
| Management | 10 | 192.168.30.0/28 | 192.168.30.1 - .14 | 192.168.30.15 |
| Development | 70 | 192.168.30.16/28 | 192.168.30.17 - .30 | 192.168.30.31 |

## Johor Bahru (JB)

Two routers (JB-R1, JB-R2) run HSRP; the virtual IP is the default gateway for each VLAN.

| VLAN | Name | Subnet | JB-R1 | JB-R2 | HSRP virtual IP |
|---|---|---|---|---|---|
| 80 | SERVER_FARM | 203.0.113.0/28 | 203.0.113.1 | 203.0.113.2 | 203.0.113.3 |
| 90 | IT | 192.168.40.16/28 | 192.168.40.17 | 192.168.40.18 | 192.168.40.19 |
| 85 | JB_WIRELESS | 192.168.40.32/28 | 192.168.40.33 | 192.168.40.34 | 192.168.40.35 |
| 95 | JB_IOT | 192.168.40.48/28 | 192.168.40.49 | 192.168.40.50 | 192.168.40.51 |

### JB IPv6 (dual stack, prefix 2001:DB8:40::/48)

| VLAN | Prefix | JB-R1 global | JB-R2 global |
|---|---|---|---|
| 80 | 2001:DB8:40:80::/64 | 2001:DB8:40:80::1 | 2001:DB8:40:80::2 |
| 85 | 2001:DB8:40:85::/64 | 2001:DB8:40:85::1 | 2001:DB8:40:85::2 |
| 90 | 2001:DB8:40:90::/64 | 2001:DB8:40:90::1 | 2001:DB8:40:90::2 |
| 95 | 2001:DB8:40:95::/64 | 2001:DB8:40:95::1 | 2001:DB8:40:95::2 |

### JB server farm (VLAN 80, gateway 203.0.113.3, DNS 203.0.113.5)

| Server | Address |
|---|---|
| Web | 203.0.113.4 |
| DNS | 203.0.113.5 |
| FTP | 203.0.113.6 |
| IoT registration | 203.0.113.7 |
| TFTP | 203.0.113.8 |
| Mail | 203.0.113.9 |
| NTP | 203.0.113.10 |
| DHCP | 203.0.113.11 |

## WAN links (HQ side)

| KL interface | Address | Branch |
|---|---|---|
| Serial0/2/0 | 200.100.10.1 | Malacca |
| Serial0/3/1 | 200.100.10.5 | Johor Bahru |
| Serial0/3/0 | 200.100.10.9 | Penang |
