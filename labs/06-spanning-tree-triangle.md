# Lab 06: Spanning tree in a redundant triangle

**Domain:** 2. Network access | **Difficulty:** Intermediate | **Time:** 35 min

## Goal
Cable three switches in a triangle, find the root bridge and the blocked port, then make the root bridge your choice instead of the default.

## Topology
```text
        SW1
       /   \
     SW2 --- SW3
```

## Addressing
No IP needed. Optional management: VLAN 1 on 10.0.0.1-3/24.

## Tasks
1. Identify the root bridge for VLAN 1 with one command.
2. Find which port is blocking and on which switch.
3. Make SW2 the root for VLAN 1 using the priority command.
4. Enable PortFast and BPDU guard on an access port of SW3.
5. Re-check the topology after SW2 becomes root.

## Verify
```text
SW2# show spanning-tree vlan 1
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    24577   (24576 + VLAN 1; 4097 if you used priority 4096)
             This bridge is the root
  ...
Interface   Role  Sts  Cost  Prio.Nbr  Type
Gi0/1       Desg  FWD  4     128.1     P2p
Gi0/2       Desg  FWD  4     128.2     P2p
```
Expected: SW2 reports "This bridge is the root"; exactly one port in the triangle shows `Altn BLK` (or `Alternate`/`BLK` depending on mode).

## Common mistakes
- Setting priority to a value that is not a multiple of 4096.
- Assuming the highest MAC wins: the lowest bridge ID (priority, then MAC) wins.
- Turning PortFast on a switch-to-switch link.

<details><summary>Solution</summary>

```text
SW2(config)# spanning-tree vlan 1 root primary
(or) SW2(config)# spanning-tree vlan 1 priority 4096
SW3(config)# interface fa0/5
SW3(config-if)# spanning-tree portfast
SW3(config-if)# spanning-tree bpduguard enable
```
</details>

## Try it in your browser
zNetLaB guided lab: [Spanning tree, a redundant triangle without a loop](https://znetlab.com/learn/guided-labs/stp-redundancy/).
