# Lab 08: Find a native VLAN mismatch

**Domain:** 2. Network access | **Difficulty:** Intermediate | **Time:** 20 min

## Goal
Two switches trunk together but the log keeps complaining and untagged traffic leaks into the wrong VLAN. Find and fix the mismatch.

## Topology
```text
 SW1 Gi0/1 (native 1) ====trunk==== Gi0/1 SW2 (native 99)
```

## Tasks
1. Read the log message on both switches.
2. Compare the native VLAN on each end of the trunk.
3. Align both ends on VLAN 99 and move the native VLAN away from VLAN 1.
4. Confirm the message stops.

## Verify
```text
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet0/1 (1), with SW2 GigabitEthernet0/1 (99).
SW1# show interfaces trunk
Port    Mode  Encapsulation  Status    Native vlan
Gi0/1   on    802.1q         trunking  99
```
After the fix, both switches show the same native VLAN and the log line stops repeating.

## Common mistakes
- Fixing only one side.
- Assuming the trunk is "down" (it is up, just unsafe).
- Using a native VLAN that also carries user traffic.

<details><summary>Solution</summary>

```text
SW1(config)# vlan 99
SW1(config)# interface g0/1
SW1(config-if)# switchport trunk native vlan 99
(repeat on SW2 if its side differs)
```
</details>

## Try it in your browser
zNetLaB guided lab: [Native VLAN mismatch](https://znetlab.com/learn/guided-labs/net-native-vlan-mismatch/).
