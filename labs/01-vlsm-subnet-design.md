# Lab 01: VLSM, cut one /24 into right-sized subnets

**Domain:** 1. Network fundamentals | **Difficulty:** Beginner | **Time:** 25 min

## Goal
Split 192.168.10.0/24 into four subnets sized for 100, 50 and 25 hosts plus a point-to-point link, then configure and test them on two routers.

## Topology
```text
 [Sales /25]--Gi0/0--R1--Gi0/3--------Gi0/0--R2--Gi0/1--[Branch LAN]
 [Eng   /26]--Gi0/1--/   10.255.0.0/30 (see table)
 [Mgmt  /27]--Gi0/2--/
```

## Addressing plan (work it out first, then check)
| Segment | Hosts needed | Prefix | Network | Usable range | Router address |
|---|---|---|---|---|---|
| Sales | 100 | /25 | 192.168.10.0 | .1 - .126 | R1 Gi0/0 = .1 |
| Engineering | 50 | /26 | 192.168.10.128 | .129 - .190 | R1 Gi0/1 = .129 |
| Management | 25 | /27 | 192.168.10.192 | .193 - .222 | R1 Gi0/2 = .193 |
| R1-R2 link | 2 | /30 | 192.168.10.224 | .225 - .226 | R1 = .225, R2 = .226 |

## Tasks
1. Assign the largest block first, then the next largest, so nothing overlaps.
2. Configure the three LAN gateways and the /30 link on R1; give R2 the far end.
3. Bring every interface up with `no shutdown`. A router LAN port only goes up/up when something is cabled to it, so connect a switch or PC to Gi0/0, Gi0/1 and Gi0/2 (or use loopbacks to stand in for them).
4. Ping R2 from R1 and confirm the router holds four connected routes.
5. Write down the broadcast address of each subnet.

## Verify
```text
R1# show ip interface brief
Interface                  IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0         192.168.10.1    YES manual up                    up
GigabitEthernet0/1         192.168.10.129  YES manual up                    up
GigabitEthernet0/2         192.168.10.193  YES manual up                    up
GigabitEthernet0/3         192.168.10.225  YES manual up                    up

R1# show ip route connected
C        192.168.10.0/25 is directly connected, GigabitEthernet0/0
C        192.168.10.128/26 is directly connected, GigabitEthernet0/1
C        192.168.10.192/27 is directly connected, GigabitEthernet0/2
C        192.168.10.224/30 is directly connected, GigabitEthernet0/3
```
(Trimmed: the codes legend, the "variably subnetted" line and, on IOS 15 and IOS-XE, one `L` /32 host route per interface are left out. The four `C` lines are the ones to count.)

Expected: four connected routes, each with the prefix length from the table, and `ping 192.168.10.226` returns `!!!!!`.

## Common mistakes
- Allocating small subnets first and running out of aligned space for the big one.
- Giving a subnet a network or broadcast address as a host address (.0/.127 in the first block).
- Using a /29 for the link; it works, but wastes four addresses.

<details><summary>Solution</summary>

```text
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.128
R1(config-if)# no shutdown
R1(config)# interface g0/1
R1(config-if)# ip address 192.168.10.129 255.255.255.192
R1(config-if)# no shutdown
R1(config)# interface g0/2
R1(config-if)# ip address 192.168.10.193 255.255.255.224
R1(config-if)# no shutdown
R1(config)# interface g0/3
R1(config-if)# ip address 192.168.10.225 255.255.255.252
R1(config-if)# no shutdown
R2(config)# interface g0/0
R2(config-if)# ip address 192.168.10.226 255.255.255.252
R2(config-if)# no shutdown
```
Broadcasts: .127, .191, .223, .227.
</details>

## Try it in your browser
Practise the same skill in the zNetLaB guided lab [VLSM: cut one /24 into four right-sized subnets](https://znetlab.com/learn/guided-labs/net-vlsm-design/) (free, no install).
