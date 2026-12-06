# CCNA cheat sheet

## Subnetting table (IPv4)

| Prefix | Mask | Block size | Usable hosts | Wildcard |
|---|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 | 0.0.0.255 |
| /25 | 255.255.255.128 | 128 | 126 | 0.0.0.127 |
| /26 | 255.255.255.192 | 64 | 62 | 0.0.0.63 |
| /27 | 255.255.255.224 | 32 | 30 | 0.0.0.31 |
| /28 | 255.255.255.240 | 16 | 14 | 0.0.0.15 |
| /29 | 255.255.255.248 | 8 | 6 | 0.0.0.7 |
| /30 | 255.255.255.252 | 4 | 2 | 0.0.0.3 |
| /31 | 255.255.255.254 | 2 | 2 (point-to-point, RFC 3021) | 0.0.0.1 |

Quick method: block size = 256 minus the interesting octet of the mask. Network = the multiple of the block size at or below the address. Broadcast = next network minus 1. Usable hosts = 2^(host bits) - 2.

Private ranges: 10.0.0.0/8, 172.16.0.0/12 (172.16 to 172.31), 192.168.0.0/16. Link-local: 169.254.0.0/16. Loopback: 127.0.0.0/8.

## Administrative distance

| Source | AD |
|---|---|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| RIP | 120 |
| iBGP | 200 |

## IPv6 basics

Global unicast 2000::/3, unique local FC00::/7 (in use FD00::/8), link-local FE80::/10, multicast FF00::/8. Documentation prefix 2001:db8::/32. Interface ID can come from SLAAC (EUI-64 or random) or manual entry.

## Common show commands by topic

| Topic | Commands |
|---|---|
| Interfaces | `show ip interface brief`, `show interfaces status`, `show interfaces g0/0`, `show running-config interface g0/0` |
| Discovery | `show cdp neighbors [detail]`, `show lldp neighbors` |
| VLAN / trunk | `show vlan brief`, `show interfaces trunk`, `show interfaces switchport` |
| MAC / ARP | `show mac address-table`, `show ip arp` |
| STP | `show spanning-tree`, `show spanning-tree vlan 10`, `show spanning-tree summary` |
| EtherChannel | `show etherchannel summary`, `show interfaces port-channel 1` |
| Routing table | `show ip route`, `show ip route 10.0.0.0`, `show ipv6 route` |
| Static / default | `show ip route static`, `show ip route | include 0.0.0.0` |
| OSPF | `show ip ospf neighbor`, `show ip ospf interface brief`, `show ip protocols`, `show ip ospf database` |
| FHRP | `show standby brief` (HSRP) |
| DHCP | `show ip dhcp binding`, `show ip dhcp pool`, `show ip dhcp conflict` |
| NAT | `show ip nat translations`, `show ip nat statistics`, `clear ip nat translation *` |
| NTP | `show ntp status`, `show ntp associations`, `show clock` |
| Logging / SNMP | `show logging`, `show snmp`, `show snmp community` |
| Port security | `show port-security`, `show port-security interface fa0/1`, `show interfaces status err-disabled` |
| Snooping / DAI | `show ip dhcp snooping binding`, `show ip arp inspection` |
| ACLs | `show access-lists`, `show ip interface g0/0 | include access list` |
| SSH / lines | `show ip ssh`, `show users`, `show line vty 0 4` |
| Config / system | `show running-config`, `show startup-config`, `show version`, `copy running-config startup-config` |

## Troubleshooting order

1. Physical: cable, `show interfaces`, speed/duplex.
2. Layer 2: VLAN, trunk allowed list, STP state, MAC table.
3. Layer 3: address and mask, gateway, `ping`, `traceroute`.
4. Routing: route exists in both directions, correct next hop.
5. Services: ACLs, NAT, DHCP, DNS.

Test the return path every time. Many "one way" failures are a missing route on the far side.
