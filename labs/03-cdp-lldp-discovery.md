# Lab 03: Discover the network with CDP and LLDP

**Domain:** 1. Network fundamentals (interfaces and cabling) | **Difficulty:** Beginner | **Time:** 20 min

## Goal
Nobody documented the cabling. Use neighbour discovery protocols to draw the topology and then switch one of them off safely.

## Topology
```text
 SW1 Gi0/1 ---- Gi0/1 SW2
 SW1 Gi0/2 ---- Gi0/0 R1
 SW2 Gi0/2 ---- Gi0/0 R2
```

## Addressing
Management only: SW1 192.168.99.1/24, SW2 192.168.99.2/24 on VLAN 99.

## Tasks
1. List neighbours of SW1 with CDP and note local port, remote device and remote port.
2. Enable LLDP globally on both switches and compare its output.
3. Disable CDP on the link facing R1 only.
4. Redraw the topology from the output alone.

## Verify
```text
SW1# show cdp neighbors
Device ID   Local Intrfce   Holdtme  Capability  Platform   Port ID
SW2         Gig 0/1         150      S I         Switch     Gig 0/1
R1          Gig 0/2         160      R B         Router     Gig 0/0
SW1# show lldp neighbors
Device ID   Local Intf   Hold-time  Capability   Port ID
SW2         Gi0/1        120        B            Gi0/1
```
Expected: one row per directly connected neighbour. After `no cdp enable` on Gi0/2 the switch stops sending and listening for CDP there, but the existing R1 entry stays in the table until its hold time runs out; run `clear cdp table` to see it vanish at once. R1 shows in `show lldp neighbors` only if it also speaks LLDP (many routers do not).

## Common mistakes
- Expecting neighbours more than one hop away; discovery is link-local.
- Leaving LLDP/CDP on towards untrusted ports (information leak).
- Forgetting `lldp run` (LLDP is off by default on IOS).

<details><summary>Solution</summary>

```text
SW1(config)# lldp run
SW1(config)# interface g0/2
SW1(config-if)# no cdp enable
SW1# clear cdp table
SW1# show cdp neighbors detail
SW2(config)# lldp run
```
`show cdp neighbors detail` adds the neighbour's management IP and software version.
</details>

## Try it in your browser
zNetLaB guided lab: [CDP and LLDP, discover the network](https://znetlab.com/learn/guided-labs/cdp-lldp-discovery/).
