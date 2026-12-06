# Lab 18: One trusted clock for the whole network

**Domain:** 4. IP services | **Difficulty:** Beginner | **Time:** 25 min

## Goal
Make one router the NTP server and let the others follow it, so logs from all devices line up.

## Topology
```text
 R1 (server, stratum 3) --- R2 --- R3
```

## Addressing
R1-R2 10.0.12.0/30 (.1/.2), R2-R3 10.0.23.0/30 (.1/.2).

## Tasks
1. Set the clock on R1 and make it an NTP master.
2. Point R2 at R1 and R3 at R2 (or at R1 via routing).
3. Wait for synchronisation.
4. Add timestamps with the date to log messages.

## Verify
```text
R2# show ntp status
Clock is synchronized, stratum 4, reference is 10.0.12.1
R2# show ntp associations
  address     ref clock  st  when  poll reach delay offset disp
*~10.0.12.1   127.127.1.1 3   12    64   377  1.0   0.5  1.2
```
`*` means synced to that peer.

## Common mistakes
- Expecting sync in seconds: it can take a few minutes.
- No route to the server.
- Peering with a stratum higher than the client's own.

<details><summary>Solution</summary>

```text
R1# clock set 10:00:00 6 December 2026
R1(config)# ntp master 3
R2(config)# ntp server 10.0.12.1
R3(config)# ntp server 10.0.23.1
R2(config)# service timestamps log datetime msec
```
</details>

## Try it in your browser
zNetLaB guided lab: [NTP, one trusted clock for the whole network](https://znetlab.com/learn/guided-labs/net-ntp-hierarchy/).
