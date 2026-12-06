# Lab 22: SSH-only management with a standard ACL

**Domain:** 5. Security fundamentals | **Difficulty:** Intermediate | **Time:** 35 min

## Goal
Replace Telnet with SSH on the VTY lines and allow it only from the admin host.

## Topology
```text
 Admin 192.168.99.10 --- SW --- R1 Gi0/0 192.168.99.1/24
 Other host 192.168.99.20 --/
```

## Tasks
1. Set a hostname and domain name, then generate a 2048-bit RSA key.
2. Create a local user and enable SSH version 2 only.
3. Restrict VTY lines to SSH with local login.
4. Add a standard ACL permitting only 192.168.99.10 and apply it to the VTYs.
5. Test from both hosts.

## Verify
```text
R1# show ip ssh
SSH Enabled - version 2.0
R1# show access-lists 10
Standard IP access list 10
    10 permit 192.168.99.10 (4 matches)
    20 deny   any log (2 matches)
```
The second host's connection is refused; the admin's succeeds.

## Common mistakes
- No domain name, so `crypto key generate rsa` is refused.
- `transport input ssh` missing, leaving Telnet open.
- ACL applied with `ip access-group` on an interface, not `access-class` on the line.

<details><summary>Solution</summary>

```text
R1(config)# hostname R1
R1(config)# ip domain-name lab.local
R1(config)# crypto key generate rsa modulus 2048
R1(config)# ip ssh version 2
R1(config)# username admin secret StrongPass123
R1(config)# access-list 10 permit host 192.168.99.10
R1(config)# access-list 10 deny any log
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# access-class 10 in
```
</details>

## Try it in your browser
zNetLaB guided lab: [Standard ACL and VTY hardening with SSH](https://znetlab.com/learn/guided-labs/acl-vty-ssh/).
