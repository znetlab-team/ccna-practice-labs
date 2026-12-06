# Lab 24: Network automation, structured data and templates

**Domain:** 6. Automation and programmability | **Difficulty:** Intermediate | **Time:** 45 min

## Goal
Read device state as JSON through a REST-style API, generate configuration from one template for several routers, and detect drift when someone edits a device by hand.

## Topology
```text
 Automation host --- mgmt LAN 192.168.0.0/24 --- R1, R2, R3, R4
```

## Addressing
Routers .1 to .4 on the management LAN; each gets a loopback matching its number (Loopback0 = N.N.N.N/32).

## Tasks
1. Enable RESTCONF (or your platform's REST API) and fetch an interface list as JSON. On IOS XE that needs `ip http secure-server`, `ip http authentication local`, `restconf` and a local user with privilege 15.
2. Write a Jinja2 template with variables for hostname, loopback and uplink description.
3. Render it for each router and push the result.
4. Run the push a second time and confirm it changes nothing (idempotent).
5. Edit one router by hand and run a diff to catch the drift.

## Verify
Fetch (from the host, HTTPS, basic authentication with the local user; the `/` in the interface name must be sent as `%2F`):
```text
GET https://192.168.0.1/restconf/data/ietf-interfaces:interfaces/interface=GigabitEthernet0%2F0
Accept: application/yang-data+json
```
To list every interface use `.../restconf/data/ietf-interfaces:interfaces`. A response body for one interface looks like this (example output, trimmed):
```text
{
  "ietf-interfaces:interface": {
    "name": "GigabitEthernet0/0",
    "description": "UPLINK-TO-MGMT",
    "type": "iana-if-type:ethernetCsmacd",
    "enabled": true,
    "ietf-ip:ipv4": {
      "address": [
        {"ip": "192.168.0.1", "netmask": "255.255.255.0"}
      ]
    },
    "ietf-ip:ipv6": {}
  }
}
```
On the device `show running-config interface loopback0` matches the rendered text.

## Common mistakes
- Treating a push as success without reading it back.
- Hard-coding values in the template instead of variables.
- Forgetting that REST on IOS XE needs `restconf` and `ip http secure-server` enabled.

<details><summary>Solution</summary>

```text
{# template #}
hostname {{ host }}
interface Loopback0
 ip address {{ n }}.{{ n }}.{{ n }}.{{ n }} 255.255.255.255
interface GigabitEthernet0/0
 description {{ uplink }}
```
Variables per router, for example `host: R1`, `n: 1`, `uplink: UPLINK-TO-MGMT`. For the hostname/loopback/description lines to be "0 changed" on a second run, push them with a method that compares first (a config-replace, or a module that checks the running config), not by pasting the lines again blindly.
Idempotent push means desired state equals running state; a second run should report "0 changed". Drift is detected by diffing a freshly rendered file against `show running-config`.
</details>

## Try it in your browser
zNetLaB guided lab: [Network automation, facts, templates, playbooks and drift](https://znetlab.com/learn/guided-labs/automation-intent/).
