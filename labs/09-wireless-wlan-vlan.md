# Lab 09: A WLAN mapped to a VLAN

**Domain:** 2. Network access (wireless) | **Difficulty:** Intermediate | **Time:** 35 min

## Goal
Publish a WPA2-protected SSID, map it to a VLAN, and get a client an address through a controller and a lightweight access point.

## Topology
```text
 Client ~~ AP1 ---- SW1 ---- WLC (management 192.168.50.5/24)
                       \--- Router/DHCP (VLAN 60 gateway 192.168.60.1/24)
```

## Addressing
| Item | Value |
|---|---|
| Management VLAN | 50, 192.168.50.0/24 |
| Client VLAN | 60, 192.168.60.0/24, DHCP |
| SSID | Corp-WiFi, WPA2-PSK (AES) |

## Tasks
1. Trunk the switch port to the controller and the AP port as access in the management VLAN. The AP also needs an address in VLAN 50 (a DHCP pool for VLAN 50 on the router, or a static address) and a way to find the controller (DHCP option 43, DNS name or a static controller entry).
2. On the controller create a dynamic interface for VLAN 60.
3. Create the WLAN, set security to WPA2 with AES, and map it to the VLAN 60 interface.
4. Associate a client and check it obtained 192.168.60.x.

## Verify
```text
SW1# show vlan brief           (VLAN 50 and 60 present, AP port in VLAN 50)
SW1# show interfaces trunk     (controller port trunking, 50 and 60 allowed)
(Cisco Controller) >show wlan summary
(Cisco Controller) >show ap summary
(Cisco Controller) >show client summary
```
In the controller GUI: Wireless > Access Points lists AP1 as registered; Monitor > Clients shows the client as associated, on WLAN Corp-WiFi, with an address in 192.168.60.0/24. The exact menu names and command words differ between AireOS and the 9800 series, and Packet Tracer's controller has a smaller subset.

## Common mistakes
- VLAN 60 not allowed on the trunk toward the controller.
- AP in the wrong access VLAN, so it never joins.
- Matching SSID but mismatched security type or passphrase.

<details><summary>Solution</summary>

Switch (VLANs 50 and 60 must exist; the router needs a subinterface or SVI in each, with a DHCP pool for 192.168.60.0/24):
```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 50,60
SW1(config)# interface g0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 50
```
Controller, GUI path (AireOS style):
1. Controller > Interfaces > New: name `clients60`, VLAN 60. Give it IP 192.168.60.5, mask 255.255.255.0, gateway 192.168.60.1, primary DHCP server 192.168.60.1 (the router, or the DHCP server's address if it is elsewhere), physical port as wired to the switch. Apply.
2. WLANs > Create New > Type WLAN: profile and SSID `Corp-WiFi`. In General set Interface to `clients60`.
3. Security > Layer 2: WPA+WPA2, WPA2 Policy with AES, Auth Key Mgmt PSK, enter the passphrase (ASCII).
4. Back in General tick Status Enabled and Apply.

The same on the AireOS CLI (the WLAN has to be disabled while you edit it):
```text
(Cisco Controller) >config interface create clients60 60
(Cisco Controller) >config interface address dynamic-interface clients60 192.168.60.5 255.255.255.0 192.168.60.1
(Cisco Controller) >config interface dhcp dynamic-interface clients60 primary 192.168.60.1
(Cisco Controller) >config wlan create 1 Corp-WiFi Corp-WiFi
(Cisco Controller) >config wlan disable 1
(Cisco Controller) >config wlan interface 1 clients60
(Cisco Controller) >config wlan security wpa enable 1
(Cisco Controller) >config wlan security wpa wpa2 enable 1
(Cisco Controller) >config wlan security wpa wpa2 ciphers aes enable 1
(Cisco Controller) >config wlan security wpa akm psk enable 1
(Cisco Controller) >config wlan security wpa akm psk set-key ascii <passphrase> 1
(Cisco Controller) >config wlan enable 1
```
On a Catalyst 9800 the same idea uses a WLAN profile, a policy profile (VLAN 60 under Access Policies) and a policy tag assigned to the AP, all in the GUI under Configuration > Tags & Profiles.
</details>

## Try it in your browser
zNetLaB guided lab: [Wireless, a WLAN mapped to a VLAN](https://znetlab.com/learn/guided-labs/wireless-wlan-vlan/).
