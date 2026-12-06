# Lab 12: OSPFv2 in a triangle

**Domain:** 3. IP connectivity | **Difficulty:** Beginner | **Time:** 40 min

## Goal
Run single-area OSPF between three routers so every office has two paths to every other.

## Topology
```text
         R1 (Pune)
        /       \
 10.0.12.0/30   10.0.13.0/30
      /           \
    R2 ---------- R3
        10.0.23.0/30
```

## Addressing
| Router | Loopback | Links |
|---|---|---|
| R1 | 1.1.1.1/32 | .1 on 10.0.12.0/30 and 10.0.13.0/30 |
| R2 | 2.2.2.2/32 | .2 on 10.0.12.0/30, .1 on 10.0.23.0/30 |
| R3 | 3.3.3.3/32 | .2 on 10.0.13.0/30, .2 on 10.0.23.0/30 |

## Tasks
1. Address links and loopbacks.
2. Enable OSPF process 1, area 0, using network statements with wildcard masks.
3. Set router IDs explicitly to the loopbacks.
4. Confirm two FULL neighbours per router and all loopbacks in the table.

## Verify
```text
R1# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2         1     FULL/DR         00:00:35    10.0.12.2       GigabitEthernet0/0
3.3.3.3         1     FULL/DR         00:00:33    10.0.13.2       GigabitEthernet0/1
R1# show ip route ospf
      2.0.0.0/32 is subnetted, 1 subnets
O        2.2.2.2 [110/2] via 10.0.12.2, 00:03:14, GigabitEthernet0/0
      3.0.0.0/32 is subnetted, 1 subnets
O        3.3.3.3 [110/2] via 10.0.13.2, 00:01:36, GigabitEthernet0/1
      10.0.0.0/8 is variably subnetted, 5 subnets, 2 masks
O        10.0.23.0/30 [110/2] via 10.0.12.2, 00:02:08, GigabitEthernet0/0
                      [110/2] via 10.0.13.2, 00:01:42, GigabitEthernet0/1
```
(Codes legend left out.) Ethernet links default to the OSPF network type "broadcast", so even a two-router /30 elects a DR and a BDR. The State column shows the role of the neighbour, not your own: here both neighbours have the higher router ID on their link, so R1 sees them as DR and is itself the BDR (check with `show ip ospf interface brief`). On R2 the same command shows R1 as FULL/BDR and R3 as FULL/DR. Which router is DR also depends on which one booted first, so your roles may be the other way round; FULL is what matters. With `ip ospf network point-to-point` on both ends of a link the state would read plain `FULL/  -`.

## Common mistakes
- Wrong wildcard (0.0.0.3 for a /30, not 0.0.0.252).
- Mismatched area numbers on the two ends.
- No neighbour at all because hello/dead timers, area ID, subnet mask or authentication differ, or the interface is passive.
- Neighbour stuck in INIT: hellos arrive in one direction only (an ACL, a wrong network statement on one side).

<details><summary>Solution</summary>

```text
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 10.0.13.0 0.0.0.3 area 0
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0
```
Repeat on R2 and R3 with their own networks.
</details>

## Try it in your browser
zNetLaB guided lab: [Triangle 01, OSPF routing](https://znetlab.com/learn/guided-labs/g-ospf-01/).
