# Lab 20: Port security on the access edge

**Domain:** 5. Security fundamentals | **Difficulty:** Beginner | **Time:** 25 min

## Goal
Limit an access port to one known MAC address and see what each violation mode does.

## Topology
```text
 PC1 --Fa0/1-- SW1 --Gi0/1-- R1       (rogue laptop plugs into Fa0/1 later)
```

## Addressing
PC1 192.168.1.10/24, gateway R1 192.168.1.1.

## Tasks
1. Set Fa0/1 to access mode and enable port security with maximum 1.
2. Use sticky learning so the first MAC is remembered.
3. Choose violation mode `shutdown`, then try a second MAC.
4. Recover the port from err-disabled.

## Verify
```text
SW1# show port-security interface fa0/1
Port Security              : Enabled
Port Status                : Secure-up
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
(after the rogue laptop is plugged in, Port Status reads Secure-shutdown)
SW1# show interfaces status err-disabled
Port      Name               Status       Reason               Err-disabled Vlans
Fa0/1                        err-disabled psecure-violation
```

## Common mistakes
- Enabling port security on a dynamic port: it must be access or trunk.
- Recovering with only `no shutdown`; you must `shutdown` first and then `no shutdown`, and unplug the rogue device first or the port errors out again.
- Maximum 1 on a port with an IP phone plus PC.

<details><summary>Solution</summary>

```text
SW1(config)# interface fa0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation shutdown
(recover)
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```
</details>

## Try it in your browser
zNetLaB guided lab: [Port security on the access edge](https://znetlab.com/learn/guided-labs/port-security/).
