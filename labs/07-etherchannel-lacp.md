# Lab 07: EtherChannel with LACP

**Domain:** 2. Network access | **Difficulty:** Intermediate | **Time:** 30 min

## Goal
Bundle three parallel cables between two switches into one logical link using LACP and prove spanning tree sees a single link.

## Topology
```text
 SW1 Gi0/1-3 ======== Gi0/1-3 SW2     (Port-channel 1, trunk)
```

## Addressing
No IP needed. Trunk VLANs 10 and 20 if you want to carry traffic.

## Tasks
1. Put Gi0/1-3 on both switches into channel-group 1 with LACP active on one side and passive or active on the other.
2. Configure the trunk on the Port-channel interface, not the members.
3. Confirm the bundle is up and all three ports are bundled.
4. Break one member (shutdown) and confirm the channel survives.

## Verify
```text
SW1# show etherchannel summary
Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Gi0/1(P)  Gi0/2(P)  Gi0/3(P)
```
`SU` means Layer 2, in use; `P` means bundled in the port-channel.

## Common mistakes
- Mixing modes: both sides `passive`, or one side `on` and the other LACP, so nothing forms.
- Members with different speed, duplex or trunk settings; the port gets suspended (`s`).
- Configuring the trunk on members only.

<details><summary>Solution</summary>

```text
SW1(config)# interface range g0/1 - 3
SW1(config-if-range)# channel-group 1 mode active
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW2(config)# interface range g0/1 - 3
SW2(config-if-range)# channel-group 1 mode passive
SW2(config)# interface port-channel 1
SW2(config-if)# switchport mode trunk
```
</details>

## Try it in your browser
zNetLaB guided lab: [EtherChannel, three cables, one logical link](https://znetlab.com/learn/guided-labs/etherchannel-lacp/).
