# Lab 11: Floating static route and administrative distance

**Domain:** 3. IP connectivity | **Difficulty:** Intermediate | **Time:** 30 min

## Goal
Run OSPF as the primary path and a static route as a backup that only appears when OSPF's route disappears.

## Topology
```text
 R1 ==== R2 (OSPF, 10.0.12.0/30, primary)
 R1 ==== R3 ==== R2 (static backup via 10.0.13.2)
```

## Addressing
R1 Gi0/0 10.0.12.1/30, R2 Gi0/0 10.0.12.2/30, R1 Gi0/1 10.0.13.1/30, R3 Gi0/0 10.0.13.2/30. R3 Gi0/1 and R2 Gi0/1 share 10.0.23.0/30 (.1 on R3, .2 on R2). Remote LAN: 172.16.2.0/24 behind R2.

## Tasks
1. Advertise 172.16.2.0/24 into OSPF on R2 and confirm R1 learns it (distance 110).
2. Add a static route on R1 to 172.16.2.0/24 via R3 with distance 200.
3. Confirm only the OSPF route is in the table.
4. Shut the R1-R2 link and watch the static route take over.

## Verify
```text
R1# show ip route | include 172.16.2.0
O        172.16.2.0 [110/2] via 10.0.12.2, 00:02:11, GigabitEthernet0/0
(after shutdown)
S        172.16.2.0 [200/0] via 10.0.13.2
```

## Common mistakes
- Leaving the default distance of 1 on the backup: it wins immediately.
- Setting backup distance below 110.
- Forgetting the route needs a return path through R3.

<details><summary>Solution</summary>

```text
R1(config)# ip route 172.16.2.0 255.255.255.0 10.0.13.2 200
```
The backup path only works if R3 and R2 can carry the traffic both ways, for example:
```text
R3(config)# ip route 172.16.2.0 255.255.255.0 10.0.23.2
R2(config)# ip route 10.0.13.0 255.255.255.252 10.0.23.1
```
The lines in Verify are the routing-table entries; the full `show ip route 172.16.2.0` prints a longer "Routing entry" block that names the distance and metric.
Lower distance wins: connected 0, static 1, EIGRP 90, OSPF 110, RIP 120.
</details>

## Try it in your browser
zNetLaB guided lab: [Administrative distance, floating static route](https://znetlab.com/learn/guided-labs/net-admin-distance/).
