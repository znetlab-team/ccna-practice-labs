# Lab 04: Troubleshoot a subnet mask that is almost right

**Domain:** 1. Network fundamentals (IPv4 addressing) | **Difficulty:** Beginner | **Time:** 20 min

## Goal
A PC with a perfectly normal address cannot reach the gateway or anything beyond it. Find and fix the fault using only show commands and ping.

## Topology
```text
 PC-A 10.1.1.200/25 --- SW --- R1 Gi0/0 10.1.1.129/26 --- ... --- Server 10.2.2.10
```

## Addressing
| Device | Intended | As found |
|---|---|---|
| R1 Gi0/0 | 10.1.1.129/25 | 10.1.1.129/26 |
| PC-A | 10.1.1.200/25 | 10.1.1.200/25 |

## Tasks
1. Ping the gateway from PC-A and note the result.
2. Compare the network address of PC-A and the router interface using the mask each one uses.
3. Correct the router interface.
4. Re-test to the server.

## Verify
```text
R1# show ip interface g0/0
Internet address is 10.1.1.129/26
R1# show ip route connected
C  10.1.1.128/26 is directly connected, GigabitEthernet0/0
```
After the fix the route reads `10.1.1.128/25` and `ping 10.2.2.10` from PC-A succeeds.

## Common mistakes
- Assuming "link is up" means "addressing is right".
- Only checking the IP and not the mask on both ends.
- Fixing the PC to match the broken router instead of the design.

<details><summary>Solution</summary>
The router believes its LAN is 10.1.1.128/26 (hosts .129-.190), so a PC at 10.1.1.200 is "not on my wire" and the router will not reply. The /25 design makes 10.1.1.128-255 one subnet. Fix: `ip address 10.1.1.129 255.255.255.128` on R1 Gi0/0.
</details>

## Try it in your browser
zNetLaB troubleshooting lab: [A subnet mask that is almost right](https://znetlab.com/learn/guided-labs/ts-wrong-mask/).
