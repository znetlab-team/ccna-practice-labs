# Lab 13: OSPF DR election and a second area

**Domain:** 3. IP connectivity | **Difficulty:** Intermediate | **Time:** 45 min

## Goal
Control which router becomes DR on a shared Ethernet segment, then add a second area behind an ABR.

## Topology
```text
 R1 --\
 R2 ---+--- SW (192.168.100.0/24, area 0) --- R4 ABR --- R5 (area 1, 10.5.0.0/24)
 R3 --/
```

## Addressing
R1-R3 and R4 on 192.168.100.1-4/24, router IDs 1.1.1.1 to 4.4.4.4 (set them with `router-id` or loopbacks); R4 to R5 link 10.4.5.0/30; R5 LAN 10.5.0.0/24.

## Tasks
1. Bring up OSPF area 0 on the shared segment and note who became DR.
2. Make R3 the DR by raising its priority, then reset the OSPF process on the routers of the segment.
3. Put the R4-R5 link and R5's LAN in area 1 (R5 on both interfaces, R4 on the link side), leave R4's shared-segment interface in area 0, and confirm R1 sees the area 1 prefix as inter-area (O IA).
4. Give R4 priority 0 on the shared segment so it never becomes DR.

## Verify
```text
R1# show ip ospf neighbor
Neighbor ID     Pri   State           Dead Time   Address         Interface
2.2.2.2         1     FULL/BDR        00:00:36    192.168.100.2   GigabitEthernet0/0
3.3.3.3         200   FULL/DR         00:00:33    192.168.100.3   GigabitEthernet0/0
4.4.4.4         0     2WAY/DROTHER    00:00:38    192.168.100.4   GigabitEthernet0/0
R1# show ip route ospf
      10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
O IA     10.4.5.0/30 [110/2] via 192.168.100.4, 00:04:10, GigabitEthernet0/0
O IA     10.5.0.0/24 [110/3] via 192.168.100.4, 00:04:10, GigabitEthernet0/0
```
(Codes legend left out.) With R3 as DR and R4 barred by priority 0, R2 wins the BDR role on the router ID. R1 is then a DROTHER: it forms FULL adjacencies only with the DR and BDR, so another DROTHER such as R4 stays at `2WAY/DROTHER` and that is normal. On R2 (the BDR) every neighbour is FULL.

## Common mistakes
- Expecting DR to change immediately: OSPF DR election is non-pre-emptive. Raising R3's priority does nothing while a DR exists; clearing only R3 just makes it the BDR. Reset OSPF on the whole segment (or at least on the current DR, so the BDR is promoted and a new election runs).
- Setting priority on the wrong interface.
- Forgetting that all inter-area traffic must traverse area 0.

<details><summary>Solution</summary>

```text
R3(config)# interface g0/0
R3(config-if)# ip ospf priority 200
R4(config)# interface g0/0
R4(config-if)# ip ospf priority 0
R1# clear ip ospf process
Reset ALL OSPF processes? [no]: yes
(repeat clear ip ospf process on R2, R3 and R4)
R4(config)# interface g0/1
R4(config-if)# ip address 10.4.5.1 255.255.255.252
R4(config-if)# ip ospf 1 area 1
R5(config)# router ospf 1
R5(config-router)# network 10.4.5.0 0.0.0.3 area 1
R5(config-router)# network 10.5.0.0 0.0.0.255 area 1
```
Priority 0 means "never DR or BDR". The tie-break is priority, then router ID.
</details>

## Try it in your browser
zNetLaB guided lab: [Multi-area OSPF and the DR election](https://znetlab.com/learn/guided-labs/ospf-multiarea-dr/).
