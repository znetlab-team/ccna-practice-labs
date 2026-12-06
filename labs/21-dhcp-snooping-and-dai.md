# Lab 21: DHCP snooping against a rogue server

**Domain:** 5. Security fundamentals | **Difficulty:** Intermediate | **Time:** 40 min

## Goal
Allow DHCP replies only from the uplink toward the real server, then use the binding table to protect ARP with Dynamic ARP Inspection.

## Topology
```text
 Real DHCP -- R1 --Gi0/1 (trusted)-- SW1 --Fa0/1-- PC
                                     SW1 --Fa0/2-- Rogue
```

## Addressing
LAN VLAN 10, 192.168.10.0/24, real server on R1.

## Tasks
1. Enable DHCP snooping globally and for VLAN 10.
2. Mark Gi0/1 as trusted.
3. Rate-limit untrusted ports to 15 packets per second.
4. Enable DAI on VLAN 10 and confirm Gi0/1 is trusted for ARP.
5. Check the binding table after the PC obtains an address.

## Verify
```text
SW1# show ip dhcp snooping binding
MacAddress          IpAddress        Lease(sec)  Type           VLAN  Interface
------------------  ---------------  ----------  -------------  ----  -----------------
00:50:79:66:68:01   192.168.10.11    86212       dhcp-snooping  10    FastEthernet0/1
Total number of bindings: 1
SW1# show ip arp inspection vlan 10
Vlan     Configuration    Operation   ACL Match          Static ACL
----     -------------    ---------   ---------          ----------
  10     Enabled          Active
```

## Common mistakes
- Forgetting to trust the uplink, so the real server's Offer is dropped too.
- Enabling DAI before bindings exist, which blocks everyone with static IPs.
- Option 82: the snooping switch inserts it into client requests, and a router acting as DHCP server drops such requests unless you add `ip dhcp relay information trust-all` there (or `no ip dhcp snooping information option` on the access switch).

<details><summary>Solution</summary>

```text
SW1(config)# interface range fa0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10
! Gi0/1 is an access port in VLAN 10, or a trunk that carries VLAN 10
SW1(config)# interface g0/1
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# ip arp inspection trust
SW1(config)# interface range fa0/1 - 2
SW1(config-if-range)# ip dhcp snooping limit rate 15
SW1(config)# ip arp inspection vlan 10
```
</details>

## Try it in your browser
zNetLaB guided lab: [DHCP snooping, a rogue server answers first](https://znetlab.com/learn/guided-labs/sec-dhcp-snooping/).
