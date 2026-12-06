# Lab 05: VLANs, trunking and router-on-a-stick

**Domain:** 2. Network access | **Difficulty:** Beginner | **Time:** 35 min

## Goal
Create VLANs 10 (Sales) and 20 (Eng) on a switch, trunk to a router, and route between them with subinterfaces.

## Topology
```text
 PC1 (VLAN10) --Fa0/1--+
                       SW1 --Gi0/1 (trunk)-- Gi0/0 R1
 PC2 (VLAN20) --Fa0/2--+
```

## Addressing
| Device | Address | Gateway |
|---|---|---|
| PC1 | 192.168.10.10/24 | 192.168.10.1 |
| PC2 | 192.168.20.10/24 | 192.168.20.1 |
| R1 Gi0/0.10 | 192.168.10.1/24 | VLAN 10 |
| R1 Gi0/0.20 | 192.168.20.1/24 | VLAN 20 |

## Tasks
1. Create both VLANs with names and assign the access ports.
2. Make Gi0/1 an 802.1Q trunk allowing only VLANs 10 and 20.
3. Create one subinterface per VLAN on R1 with `encapsulation dot1q`.
4. Ping PC2 from PC1.

## Verify
```text
SW1# show vlan brief
10   Sales    active    Fa0/1
20   Eng      active    Fa0/2
SW1# show interfaces trunk
Port    Mode  Encapsulation  Status    Native vlan
Gi0/1   on    802.1q         trunking  1
Port    Vlans allowed on trunk
Gi0/1   10,20
R1# show ip route connected
C  192.168.10.0/24 is directly connected, GigabitEthernet0/0.10
C  192.168.20.0/24 is directly connected, GigabitEthernet0/0.20
```
Expected: both subinterface routes present and the ping works (first packet may time out while ARP resolves).

## Common mistakes
- Forgetting `no shutdown` on the physical R1 interface.
- A subinterface number that does not match its `encapsulation dot1q` VLAN (works, but confuses people).
- Leaving a port in VLAN 1 because the `switchport access vlan` line was mistyped.
- On some platforms a trunk needs `switchport trunk encapsulation dot1q` first.

<details><summary>Solution</summary>

```text
SW1(config)# vlan 10
SW1(config-vlan)# name Sales
SW1(config)# vlan 20
SW1(config-vlan)# name Eng
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config)# interface fa0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 20
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
```
</details>

## Try it in your browser
zNetLaB guided lab: [Enterprise campus, VLANs, trunking and router-on-a-stick](https://znetlab.com/learn/guided-labs/campus-vlan/).
