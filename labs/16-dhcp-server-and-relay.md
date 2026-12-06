# Lab 16: DHCP server and relay

**Domain:** 4. IP services | **Difficulty:** Intermediate | **Time:** 35 min

## Goal
A router serves addresses for a LAN that sits one hop away; the router in the middle forwards the broadcasts with a relay.

## Topology
```text
 PC (DHCP) -- SW -- R1 (relay) ---- 10.0.0.0/30 ---- R2 (DHCP server)
 LAN 192.168.10.0/24, gateway R1 = .1
```

## Addressing
R1 LAN Gi0/0 192.168.10.1/24; R1-R2 link 10.0.0.1/30 and 10.0.0.2/30. R2 must have a route back to 192.168.10.0/24.

## Tasks
1. Exclude 192.168.10.1-10 on R2 and create a pool for 192.168.10.0/24 with default router and DNS server.
2. Add a static route on R2 back to the LAN.
3. Configure `ip helper-address 10.0.0.2` on the R1 LAN interface.
4. Set the PC to DHCP and confirm it receives an address.

## Verify
```text
R2# show ip dhcp binding
Bindings from all pools not associated with VRF:
IP address      Client-ID/              Lease expiration        Type       State      Interface
                Hardware address/
                User name
192.168.10.11   0100.5079.6668.01       Dec 08 2026 09:12 AM    Automatic  Active     GigabitEthernet0/0
R2# show ip dhcp pool
Pool LAN10 :
 Utilization mark (high/low)    : 100 / 0
 Total addresses                : 254
 Leased addresses               : 1
 Excluded addresses             : 10
```
(The Client-ID is the MAC address with a `01` hardware-type byte in front. Trimmed output; the lease is one day by default.)

## Common mistakes
- No route from the server back to the client subnet: the Offer is lost.
- Helper-address placed on the server-facing interface instead of the client-facing one.
- Forgetting to exclude the gateway address from the pool.

<details><summary>Solution</summary>

```text
R2(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
R2(config)# ip dhcp pool LAN10
R2(dhcp-config)# network 192.168.10.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.10.1
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# exit
R2(config)# ip route 192.168.10.0 255.255.255.0 10.0.0.1
R1(config)# interface g0/0
R1(config-if)# ip helper-address 10.0.0.2
```
</details>

## Try it in your browser
zNetLaB guided lab: [DHCP server and relay, an address from one hop away](https://znetlab.com/learn/guided-labs/dhcp-server-relay/).
