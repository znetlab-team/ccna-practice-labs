# Lab 02: IPv6 addressing across a routed link

**Domain:** 1. Network fundamentals | **Difficulty:** Beginner | **Time:** 30 min

## Goal
Give two LAN segments and one transit link IPv6 /64 prefixes, enable IPv6 routing, and prove end-to-end reachability with static routes.

## Topology
```text
 PC1 --- R1 ===== R2 --- PC2
      2001:db8:1::/64   2001:db8:12::/64   2001:db8:2::/64
```

## Addressing
| Device | Interface | IPv6 address |
|---|---|---|
| R1 | Gi0/0 (LAN) | 2001:db8:1::1/64 |
| R1 | Gi0/1 (link) | 2001:db8:12::1/64 |
| R2 | Gi0/1 (link) | 2001:db8:12::2/64 |
| R2 | Gi0/0 (LAN) | 2001:db8:2::1/64 |
| PC1 / PC2 | NIC | SLAAC or ::10 / ::10 manually |

## Tasks
1. Enable IPv6 forwarding on both routers.
2. Configure the addresses above.
3. Add a static route on each router to the far LAN.
4. Confirm the link-local and global addresses on one interface.
5. Ping PC2 from PC1.

## Verify
```text
R1# show ipv6 interface brief
GigabitEthernet0/0   [up/up]
    FE80::C801:1FF:FE2C:8
    2001:DB8:1::1
R1# show ipv6 route static
S   2001:DB8:2::/64 [1/0]
     via 2001:DB8:12::2
```
Expected: each interface shows a FE80:: link-local and the global address; the static route lists the next hop on the link.

## Common mistakes
- Forgetting `ipv6 unicast-routing`: the router will not forward even though the addresses are fine.
- Using a link-local next hop without naming the exit interface.
- Typing a prefix that does not match across the link (/64 on one side, /126 on the other).

<details><summary>Solution</summary>

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:1::1/64
R1(config-if)# no shutdown
R1(config)# interface g0/1
R1(config-if)# ipv6 address 2001:db8:12::1/64
R1(config-if)# no shutdown
R1(config)# ipv6 route 2001:db8:2::/64 2001:db8:12::2
R2(config)# ipv6 unicast-routing
R2(config)# interface g0/1
R2(config-if)# ipv6 address 2001:db8:12::2/64
R2(config-if)# no shutdown
R2(config)# interface g0/0
R2(config-if)# ipv6 address 2001:db8:2::1/64
R2(config-if)# no shutdown
R2(config)# ipv6 route 2001:db8:1::/64 2001:db8:12::1
```
</details>

## Try it in your browser
See the zNetLaB guided lab [IPv6: two /64 segments across a routed link](https://znetlab.com/learn/guided-labs/ipv6-dual-lan/).
