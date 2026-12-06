# Lab 14: HSRP, take over when the uplink dies

**Domain:** 3. IP connectivity (first-hop redundancy) | **Difficulty:** Intermediate | **Time:** 35 min

## Goal
Give a LAN a virtual gateway shared by two routers and prove the standby takes over when the active router loses its uplink.

## Topology
```text
              +-- R1 (active)  --+
 PC --- SW ---+                  +--- ISP/core
              +-- R2 (standby) --+
```

## Addressing
LAN 192.168.1.0/24; R1 .2, R2 .3, virtual IP .1; PC 192.168.1.10 gateway .1.

## Tasks
1. Configure HSRP group 1 version 2 with virtual IP 192.168.1.1 on both routers.
2. Set R1 priority 110 with preempt; R2 keeps the default priority 100 but also gets preempt.
3. Track the uplink interface on R1 and decrement priority by 20 when it fails.
4. Shut the R1 uplink and confirm R2 becomes active.

## Verify
```text
R1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/0       1    110 P Active  local           192.168.1.3     192.168.1.1
(after uplink shut)
Gi0/0       1     90 P Standby 192.168.1.3     local           192.168.1.1
```

## Common mistakes
- Forgetting `preempt` on R1: it comes back but does not retake the role.
- Forgetting `preempt` on R2: R1's priority falls to 90, yet the standby (100) does not take over, because without preempt a standby never overrules a live active router.
- Tracking with a decrement that is not larger than the priority gap (110 - 20 = 90 is below R2's 100, so R2 wins; a decrement of 5 would leave R1 at 105 and nothing would change).
- PCs pointed at a real router IP instead of the virtual IP.

<details><summary>Solution</summary>

```text
R1(config)# track 1 interface g0/1 line-protocol
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.2 255.255.255.0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 192.168.1.1
R1(config-if)# standby 1 priority 110
R1(config-if)# standby 1 preempt
R1(config-if)# standby 1 track 1 decrement 20
R2(config)# interface g0/0
R2(config-if)# ip address 192.168.1.3 255.255.255.0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 192.168.1.1
R2(config-if)# standby 1 preempt
```
</details>

## Try it in your browser
zNetLaB guided lab: [HSRP, pull the uplink, watch the standby take over](https://znetlab.com/learn/guided-labs/hsrp-tracking/).
