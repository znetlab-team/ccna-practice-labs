# Lab 15: Troubleshoot a missing return route

**Domain:** 3. IP connectivity | **Difficulty:** Beginner | **Time:** 25 min

## Goal
The ping from the PC leaves, reaches the far router, and the server answers, yet the PC sees timeouts. Find where the reply dies.

## Topology
```text
 PC 10.1.1.10 -- R1 -- 10.0.0.0/30 -- R2 -- Server 10.2.2.10
```

## Tasks
1. Trace from the PC towards the server and note the last hop that answers (it will be R1: R2 receives the probes but cannot answer them either, and neither can the server).
2. Check the routing table on the remote router for the PC's network.
3. Add the missing route and retest.

## Verify
```text
R2# show ip route 10.1.1.0
% Network not in table
(after the fix)
R2# show ip route 10.1.1.0
Routing entry for 10.1.1.0/24
  Known via "static", distance 1, metric 0
  Routing Descriptor Blocks:
  * 10.0.0.1
      Route metric is 0, traffic share count is 1
```
Expected: pings succeed end to end. With `debug ip icmp` on R2 (labs only!) before the fix you see lines such as `ICMP: dst (10.1.1.10) host unreachable sent to 10.2.2.10`: the server's replies reach R2 and R2 has nowhere to send them.

## Common mistakes
- Testing only one direction.
- Fixing the symptom with a default route on the wrong router.
- Trusting "the server is up" instead of checking its path back.

<details><summary>Solution</summary>
`R2(config)# ip route 10.1.1.0 255.255.255.0 10.0.0.1`
</details>

## Try it in your browser
zNetLaB troubleshooting lab: [Missing return route](https://znetlab.com/learn/guided-labs/ts-missing-return-route/).
