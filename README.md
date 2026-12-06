# CCNA practice labs

24 free, hands-on practice labs that follow the topic areas of the Cisco CCNA 200-301 exam. Each lab gives you a goal, an ASCII topology, an addressing table, tasks, verification commands with example output, common mistakes, and a collapsed solution you can open when you are stuck.

The labs are written for IOS-style command lines and are not tied to one tool. Use whatever you have.

## Labs

| # | Lab | Topic area | Level | Time |
|---|---|---|---|---|
| 01 | [VLSM, cut one /24 into right-sized subnets](labs/01-vlsm-subnet-design.md) | 1. Network fundamentals | Beginner | 25 min |
| 02 | [IPv6 addressing across a routed link](labs/02-ipv6-dual-lan.md) | 1. Network fundamentals | Beginner | 30 min |
| 03 | [Discover the network with CDP and LLDP](labs/03-cdp-lldp-discovery.md) | 1. Network fundamentals (interfaces and cabling) | Beginner | 20 min |
| 04 | [Troubleshoot a subnet mask that is almost right](labs/04-troubleshoot-wrong-mask.md) | 1. Network fundamentals (IPv4 addressing) | Beginner | 20 min |
| 05 | [VLANs, trunking and router-on-a-stick](labs/05-vlans-trunk-router-on-a-stick.md) | 2. Network access | Beginner | 35 min |
| 06 | [Spanning tree in a redundant triangle](labs/06-spanning-tree-triangle.md) | 2. Network access | Intermediate | 35 min |
| 07 | [EtherChannel with LACP](labs/07-etherchannel-lacp.md) | 2. Network access | Intermediate | 30 min |
| 08 | [Find a native VLAN mismatch](labs/08-native-vlan-mismatch.md) | 2. Network access | Intermediate | 20 min |
| 09 | [A WLAN mapped to a VLAN](labs/09-wireless-wlan-vlan.md) | 2. Network access (wireless) | Intermediate | 35 min |
| 10 | [Static routing between two LANs](labs/10-static-routing-two-lans.md) | 3. IP connectivity | Beginner | 30 min |
| 11 | [Floating static route and administrative distance](labs/11-floating-static-admin-distance.md) | 3. IP connectivity | Intermediate | 30 min |
| 12 | [OSPFv2 in a triangle](labs/12-ospf-single-area-triangle.md) | 3. IP connectivity | Beginner | 40 min |
| 13 | [OSPF DR election and a second area](labs/13-ospf-dr-election-multiarea.md) | 3. IP connectivity | Intermediate | 45 min |
| 14 | [HSRP, take over when the uplink dies](labs/14-hsrp-first-hop-redundancy.md) | 3. IP connectivity (first-hop redundancy) | Intermediate | 35 min |
| 15 | [Troubleshoot a missing return route](labs/15-troubleshoot-missing-return-route.md) | 3. IP connectivity | Beginner | 25 min |
| 16 | [DHCP server and relay](labs/16-dhcp-server-and-relay.md) | 4. IP services | Intermediate | 35 min |
| 17 | [NAT, overload for users and a static entry for a server](labs/17-nat-overload-and-static.md) | 4. IP services | Intermediate | 40 min |
| 18 | [One trusted clock for the whole network](labs/18-ntp-hierarchy.md) | 4. IP services | Beginner | 25 min |
| 19 | [Syslog and SNMP for monitoring](labs/19-syslog-and-snmp.md) | 4. IP services | Intermediate | 30 min |
| 20 | [Port security on the access edge](labs/20-port-security.md) | 5. Security fundamentals | Beginner | 25 min |
| 21 | [DHCP snooping against a rogue server](labs/21-dhcp-snooping-and-dai.md) | 5. Security fundamentals | Intermediate | 40 min |
| 22 | [SSH-only management with a standard ACL](labs/22-vty-ssh-and-standard-acl.md) | 5. Security fundamentals | Intermediate | 35 min |
| 23 | [Named extended ACL, allow web, block the rest](labs/23-named-extended-acl.md) | 5. Security fundamentals | Intermediate | 35 min |
| 24 | [Network automation, structured data and templates](labs/24-network-automation-basics.md) | 6. Automation and programmability | Intermediate | 45 min |

Also see [CHEATSHEET.md](CHEATSHEET.md) for a subnetting table and the show commands per topic.

## How to use them

1. Read the goal and the addressing table, then build the topology in your tool of choice.
2. Try the tasks without opening the solution.
3. Compare your output with the verification section. Output is in our own words and trimmed; your platform may format columns differently, which is fine.
4. Open the solution only after you have tried. Then break something on purpose and fix it.

Works with:

- **Cisco Packet Tracer** (free with a NetAcad account): fine for most labs. Some commands (for example RESTCONF or advanced LACP behaviour) are limited or missing.
- **GNS3 / EVE-NG / Cisco CML**: use real or virtual IOS images you are licensed to use. Full command support, more setup work.
- **zNetLaB** (browser, no install): each lab links to a matching guided lab where one exists, with automatic task checking.
- Real hardware: second-hand 2960 and 2911-class devices still cover the whole syllabus.

Small differences between platforms (interface names, default timers, output columns) are normal. The concepts and the verification logic are what matter.

## Practise online free

If you do not want to install anything, zNetLaB runs routers, switches and PCs in the browser: https://znetlab.com/free-ccna-labs. Each lab above links to a matching guided lab when there is one. zNetLaB is the project behind this repository; the labs here stand on their own and work in any simulator.

## Contributing

Corrections and new labs are welcome.

- Open an issue for wrong commands, wrong output, or unclear tasks. Say which lab and which platform you tested on.
- For a pull request: one lab per file in `labs/`, same section order as the existing labs, original wording and diagrams, outputs you have actually seen or that are clearly marked as example output.
- Do not paste vendor documentation or help text. Commands and show formats are fine; explanations must be your own.

## Disclaimer

Cisco, CCNA and Packet Tracer are trademarks of Cisco Systems. This project is not affiliated with or endorsed by Cisco. Lab outputs are examples and may differ from your device.

## License

Text and diagrams: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "zNetLaB CCNA practice labs".
