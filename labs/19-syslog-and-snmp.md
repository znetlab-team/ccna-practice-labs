# Lab 19: Syslog and SNMP for monitoring

**Domain:** 4. IP services | **Difficulty:** Intermediate | **Time:** 30 min

## Goal
Send router logs to a central server at a sensible severity and allow read-only SNMP polling from one monitoring host.

## Topology
```text
 R1 ---- SW ---- Monitoring host 192.168.99.10
```

## Addressing
R1 Gi0/0 192.168.99.1/24.

## Tasks
1. Send logs to 192.168.99.10 at severity informational (6) and above.
2. Add a read-only SNMPv2c community restricted by an ACL, or better an SNMPv3 user.
3. Trigger a link flap and observe the message locally and on the server.
4. Confirm which severities the buffer holds.

## Verify
```text
R1# show logging
Syslog logging: enabled (0 messages dropped, 0 messages rate-limited, 0 flushes, 0 overruns, xml disabled, filtering disabled)
    Buffer logging:  level informational, 24 messages logged, xml disabled,
    Trap logging: level informational, 24 message lines logged
        Logging to 192.168.99.10  (udp port 514, audit disabled,
              link up),
              24 message lines logged, ...
Log Buffer (8192 bytes):
*Dec  6 10:08:50: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
R1# show snmp community
Community name: monitorRO
Community Index: monitorRO
Community SecurityName: monitorRO
storage-type: nonvolatile        active  access-list: 10
```
(Trimmed. The `Buffer logging` line only appears once `logging buffered` is on, see the solution.)

## Common mistakes
- Using `public`/`private` communities.
- Severity numbers confused: 0 emergencies ... 7 debugging; a lower level means fewer messages.
- No source-interface, so the server sees an unexpected address.

<details><summary>Solution</summary>

```text
R1(config)# logging host 192.168.99.10
R1(config)# logging trap informational
R1(config)# logging buffered 8192 informational
R1(config)# access-list 10 permit host 192.168.99.10
R1(config)# snmp-server community monitorRO RO 10
R1(config)# logging source-interface g0/0
```
</details>

## Try it in your browser
zNetLaB guided lab: [NTP, syslog and SNMP for the management plane](https://znetlab.com/learn/guided-labs/ntp-syslog-snmp/).
