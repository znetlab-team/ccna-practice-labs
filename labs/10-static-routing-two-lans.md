# Lab 10: Static routing between two LANs

**Domain:** 3. IP connectivity | **Difficulty:** Beginner | **Time:** 30 min

## Goal
Connect two LANs through two routers using static routes in both directions.

## Topology
```text
 PC1 --- SW1 --- R1 ======== R2 --- SW2 --- PC2
 192.168.1.0/24  .1   10.0.0.0/30  .2   192.168.2.0/24
```

## Addressing
| Device | Interface | Address |
|---|---|---|
| R1 | Gi0/0 / Gi0/1 | 192.168.1.1/24 / 10.0.0.1/30 |
| R2 | Gi0/1 / Gi0/0 | 10.0.0.2/30 / 192.168.2.1/24 |
| PC1 | | 192.168.1.10/24 gw .1 |
| PC2 | | 192.168.2.10/24 gw .1 |

## Tasks
1. Address everything and bring interfaces up.
2. Add a static route on each router to the remote LAN.
3. Test from PC1 to PC2.
4. Remove one route and observe the failure pattern.

## Verify
```text
R1# show ip route static
S        192.168.2.0/24 [1/0] via 10.0.0.2
R1# ping 192.168.2.10
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/4 ms
```

## Common mistakes
- Adding the route on only one router; the ping arrives but the reply has no way back.
- Using the interface name of a multi-access link where a next hop is needed.
- Wrong mask on the route (`255.255.255.0` vs `255.255.255.252`).

<details><summary>Solution</summary>

```text
R1(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2
R2(config)# ip route 192.168.1.0 255.255.255.0 10.0.0.1
```
</details>

## Try it in your browser
zNetLaB guided lab: [Static routing between two LANs](https://znetlab.com/learn/guided-labs/static-routing/).
