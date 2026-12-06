# Lab 17: NAT, overload for users and a static entry for a server

**Domain:** 4. IP services | **Difficulty:** Intermediate | **Time:** 40 min

## Goal
Let a private LAN reach the internet through one public address (PAT) and publish an inside web server through a static NAT.

## Topology
```text
 PC 192.168.1.10 --- SW --- R1 (NAT) --- 203.0.113.0/29 --- ISP
 Web 192.168.1.50 --/
```

## Addressing
R1 inside Gi0/0 192.168.1.1/24; R1 outside Gi0/1 203.0.113.2/29; ISP 203.0.113.1. Static public address 203.0.113.3, in the same /29 (a /30 would make .3 its broadcast address).

## Tasks
1. Mark inside and outside interfaces.
2. Create a standard ACL matching 192.168.1.0/24.
3. Configure overload on the outside interface.
4. Add a static NAT for the web server.
5. Generate traffic and read the translations.

## Verify
```text
R1# show ip nat translations
Pro Inside global        Inside local        Outside local      Outside global
icmp 203.0.113.2:1       192.168.1.10:1      198.51.100.9:1     198.51.100.9:1
--- 203.0.113.3          192.168.1.50        ---                ---
R1# show ip nat statistics
Total active translations: 2 (1 static, 1 dynamic; 1 extended)
```

## Common mistakes
- Inside/outside swapped on the interfaces.
- ACL matching the wrong network, so nothing translates.
- No default route towards the ISP.

<details><summary>Solution</summary>

```text
R1(config)# interface g0/0
R1(config-if)# ip nat inside
R1(config)# interface g0/1
R1(config-if)# ip nat outside
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat inside source list 1 interface g0/1 overload
R1(config)# ip nat inside source static 192.168.1.50 203.0.113.3
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.1
```
</details>

## Try it in your browser
zNetLaB guided lab: [NAT, a pool out and a server published in](https://znetlab.com/learn/guided-labs/nat-publish-and-pool/).
