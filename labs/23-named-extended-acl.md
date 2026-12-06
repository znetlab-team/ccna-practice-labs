# Lab 23: Named extended ACL, allow web, block the rest

**Domain:** 5. Security fundamentals | **Difficulty:** Intermediate | **Time:** 35 min

## Goal
Let users reach the server over HTTP and HTTPS only, keep ping working for staff, and place the ACL close to the source.

## Topology
```text
 Users 10.1.1.0/24 --- R1 Gi0/0 ---- R1 Gi0/1 --- Server 10.2.2.10
```

## Tasks
1. Create a named extended ACL `USERS-IN`.
2. Permit TCP from the user LAN to 10.2.2.10 on ports 80 and 443.
3. Permit ICMP echo only.
4. Apply inbound on Gi0/0 and test each service.
5. Read the hit counters.

## Verify
```text
R1# show access-lists USERS-IN
Extended IP access list USERS-IN
    10 permit tcp 10.1.1.0 0.0.0.255 host 10.2.2.10 eq www (12 matches)
    20 permit tcp 10.1.1.0 0.0.0.255 host 10.2.2.10 eq 443
    30 permit icmp 10.1.1.0 0.0.0.255 host 10.2.2.10 echo (4 matches)
    40 deny   ip any any log (7 matches)
```

## Common mistakes
- Relying on the implicit deny and not noticing it also blocks DHCP, DNS or routing protocols.
- Wrong direction (`out` instead of `in`).
- Ordering: a broad permit above a specific deny.

<details><summary>Solution</summary>

```text
R1(config)# ip access-list extended USERS-IN
R1(config-ext-nacl)# permit tcp 10.1.1.0 0.0.0.255 host 10.2.2.10 eq 80
R1(config-ext-nacl)# permit tcp 10.1.1.0 0.0.0.255 host 10.2.2.10 eq 443
R1(config-ext-nacl)# permit icmp 10.1.1.0 0.0.0.255 host 10.2.2.10 echo
R1(config-ext-nacl)# deny ip any any log
R1(config)# interface g0/0
R1(config-if)# ip access-group USERS-IN in
```
</details>

## Try it in your browser
zNetLaB guided lab: [Named extended ACL](https://znetlab.com/learn/guided-labs/net-acl-named-extended/).
