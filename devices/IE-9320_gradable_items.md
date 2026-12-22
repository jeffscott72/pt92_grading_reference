# IE-9320: every gradable item (Packet Tracer 9.2)

892 distinct gradable items after configuring every feature the experiments cover (2408 raw items on a new device, 4018 after configuration).

Repeated entries are collapsed: `<port>` is any interface, `<line>` any VTY line, and `<...>` one entry of a list (an ACL, a pool, a process). **Values** lists each code and the command that produced it; `default` = value on a new device.

| Status | Items |
|---|---|
| not changed by any tested command | 341 |
| changed by a tested command | 217 |
| appeared when configured | 323 |
| changed as side effect | 11 |

The device's running-config and startup-config are also gradable: `IOS Configuration > Running Configuration > LINES > <line>` holds each config line, and `Entire Config` holds the whole config as text chunks.

## Device Model

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Device Model | Hardware model of the device | text | `IE-9320` |  |  |

## Custom Model Name

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Model Name | Custom model name set for the device | text / list (empty by default) | `(empty)` |  |  |

## Device Type

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Device Type | Device category code (0 router, 1 switch, 16 multilayer switch, ...) | number / code | `16` |  |  |

## Power

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | 0/1 flag | `1` |  |  |

## In Physical Shape

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| In Physical Shape | Physical-workspace shape the device sits in | text / list (empty by default) | `(empty)` |  |  |

## In Logical Shape

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| In Logical Shape | Logical-workspace shape the device sits in | text / list (empty by default) | `(empty)` |  |  |

## Ports

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Ports > <port> > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | number / code | `(empty)` | `10` = ip access-group 10 in / 101 out | ip access-group 10 in / 101 out |
| Ports > <port> > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | number / code | `(empty)` | `101` = ip access-group 10 in / 101 out | ip access-group 10 in / 101 out |
| Ports > <port> > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | text | `(empty)` | `(empty)`, `V6` | ipv6 traffic-filter V6 in / out |
| Ports > <port> > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | text | `(empty)` | `(empty)`, `V6` | ipv6 traffic-filter V6 in / out |
| Ports > <port> > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | 0/1 flag | `1` | `0` = shutdown; `1` = interface vlan 10 SVI / no shutdown | shutdown; no shutdown |
| Ports > <port> > Port Type | Port media code: 5 or 6 = fiber (see the reference's Port Type codes) | number / code | `4`, `17` | `2` = copper Ethernet (10 Mb); `3` = copper FastEthernet; `4` = copper GigabitEthernet / default; `5` = FIBER FastEthernet; `6` = FIBER GigabitEthernet; `7` = serial; `16` = port-channel (EtherChannel); `17` = VLAN interface / interface vlan 10 SVI; `25` = tunnel / interface tunnel 0 (GRE); `29` = Virtual-Access | (see codes) |
| Ports > <port> > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | number / code | `14400000` | `600000` = arp timeout 600; `14400000` = interface vlan 10 SVI / interface tunnel 0 (GRE) | arp timeout 600 |
| Ports > <port> > Bandwidth Auto Negotiate | Speed setting: autoNegotiate=true/false and bandwidth in kbps (speed / bandwidth) | key=value text | `autoNegotiate=true bandwidth=1000000` | `autoNegotiate=false bandwidth=512` = bandwidth 512; `autoNegotiate=true bandwidth=1000000` = default | bandwidth 512 |
| Ports > <port> > Duplex Auto Negotiate | Duplex setting: autoNegotiate=true/false and isFullDuplex=true/false (duplex) | key=value text | `autoNegotiate=true isFullDuplex=false` |  |  |
| Ports > <port> > BIA | Burned-in MAC address | MAC address | `0050.0F7C.0A01`, `0050.0F7C.0A02`, `0050.0F7C.0A03` … |  |  |
| Ports > <port> > MAC Address | MAC address in use (mac-address overrides the BIA) | MAC address | `0050.0F7C.0A01`, `0050.0F7C.0A02`, `0050.0F7C.0A03` … |  |  |
| Ports > <port> > Description | Interface description | text | `(empty)` | `(empty)`, `WAN-LINK` | description WAN-LINK |
| Ports > <port> > Link to  | Device/port this port is cabled to | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Link to <device> > Cable Fault | **Template row** (seen on a live link 2026-12-22; graded on the PT8200, C9200L and PC): the cable's authored fault, on both ends of the cable; appears only while a cable is connected | text | `None` | `None`, `CopperOpen`, `FiberBreak`, `TwoPair`, `OverLengthCopper` (also accepted: `CopperShort`, `SplitPair`, `FiberOverLength`, `FiberDirtyConnector`). Exact, case-sensitive match; a missing cable is Incorrect | no command; the student deletes the cable and draws a new one |
| Ports > <port> > Tx Ring Limit | tx-ring-limit value | number / code | `10` | `10` = interface tunnel 0 (GRE) / default | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > LLDP Transmit | LLDP transmit on this port (1 on, 0 = no lldp transmit) | 0/1 flag | `1` | `0` = no lldp transmit; `1` = interface vlan 10 SVI / interface tunnel 0 (GRE) | no lldp transmit |
| Ports > <port> > LLDP Receive | LLDP receive on this port (1 on, 0 = no lldp receive) | 0/1 flag | `1` | `0` = no lldp receive; `1` = interface vlan 10 SVI / interface tunnel 0 (GRE) | no lldp receive |
| Ports > <port> > Port Up | Line protocol up (1) or down (0) | 0/1 flag | `0`, `1` | `0` = default; `1` = interface vlan 10 SVI / interface tunnel 0 (GRE) | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Port Mode | Switchport mode (administrative) | 0/1 flag | `1` | `0` = trunk (switchport mode trunk) / switchport mode trunk; `1` = access / not trunk (default) / default | switchport mode trunk; interface port-channel 1 switchport mode trunk |
| Ports > <port> > Storm Control | storm-control level, percent (100 = off) | number / code | `100` | `50` = storm-control broadcast level 50; `100` = default | storm-control broadcast level 50 |
| Ports > <port> > Bpdufilter | spanning-tree bpdufilter on the port | 0/1 flag | `0` | `0` = spanning-tree bpdufilter disable / default; `1` = spanning-tree bpdufilter enable | spanning-tree bpdufilter enable; spanning-tree bpdufilter disable |
| Ports > <port> > Bpduguard | spanning-tree bpduguard on the port | 0/1 flag | `0` | `0` = spanning-tree bpduguard disable / default; `1` = spanning-tree bpduguard enable | spanning-tree bpduguard enable; spanning-tree bpduguard disable |
| Ports > <port> > Root guard | spanning-tree guard root (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree guard root (side effect) | spanning-tree guard root |
| Ports > <port> > Loop guard | spanning-tree guard loop (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree guard loop (side effect) | spanning-tree guard loop |
| Ports > <port> > Access VLAN | switchport access vlan | number / code | `1` | `1` = default; `10` = switchport access vlan 10 | switchport access vlan 10 |
| Ports > <port> > Native VLAN | switchport trunk native vlan | number / code | `1` | `1` = default; `99` = switchport trunk native vlan 99 | switchport trunk native vlan 99 |
| Ports > <port> > PortFast | spanning-tree portfast | number / code | `0` | `0` = off / default; `1` = spanning-tree portfast / spanning-tree portfast; `2` = spanning-tree portfast trunk / spanning-tree portfast trunk (on trunk) | spanning-tree portfast; spanning-tree portfast trunk (on trunk) |
| Ports > <port> > L2Nat List | Layer 2 NAT entries | text / list (empty by default) | `(empty)` |  | created by: switchport (g1/0/4 back); channel-group 1 mode active |
| Ports > <port> > Trunk VLANs > <allowed VLAN range> | One entry per allowed VLAN range; the value is the entry's text | text | `1-1005` | `10` = switchport trunk allowed vlan 10,20,99; `20` = switchport trunk allowed vlan 10,20,99; `30` = switchport trunk allowed vlan add 30; `99` = switchport trunk allowed vlan 10,20,99 | created by: switchport trunk allowed vlan 10,20,99; switchport trunk allowed vlan add 30 |
| Ports > <port> > CDP Enabled | CDP on (1) / off (0) (cdp enable / cdp run) | 0/1 flag | `1` | `0` = no cdp enable; `1` = interface vlan 10 SVI / interface tunnel 0 (GRE) | no cdp enable |
| Ports > <port> > Voice Vlan | switchport voice vlan (0 = none) | number / code | `0` | `0` = default; `20` = switchport voice vlan 20 | switchport voice vlan 20 |
| Ports > <port> > Etherchannel Proxy | List of entries (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: switchport (g1/0/4 back) |
| Ports > <port> > Nonegotiate | switchport nonegotiate (1 on) | 0/1 flag | `0` | `0` = default; `1` = switchport nonegotiate | switchport nonegotiate |
| Ports > <port> > Dynamic Mode | DTP mode | number / code | `1` | `0` = dynamic desirable / switchport mode dynamic desirable; `1` = dynamic auto (C9200L default) / default; `2` = trunk / switchport mode trunk; `3` = access / switchport mode access | switchport mode access; switchport mode trunk; switchport mode dynamic desirable |
| Ports > <port> > Switchport Trunk Encapsulation | Trunk encapsulation | 0/1 flag | `1` | `1` = dot1q (only value PT accepts; isl/negotiate rejected) | (see codes) |
| Ports > <port> > Port Security Proxy | List of entries (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: switchport (g1/0/4 back); channel-group 1 mode active |
| Ports > <port> > DHCP Snooping Trust | ip dhcp snooping trust (1 on) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp snooping trust | ip dhcp snooping trust |
| Ports > <port> > DHCP Snooping Limit Rate | ip dhcp snooping limit rate (4294967295 = no limit) | number / code | `4294967295` | `10` = ip dhcp snooping limit rate 10; `4294967295` = default | ip dhcp snooping limit rate 10 |
| Ports > <port> > Dot1x Pae Authenticator | dot1x pae authenticator (1 on) | 0/1 flag | `0` |  | created by: switchport (g1/0/4 back); channel-group 1 mode active |
| Ports > <port> > Auth Port-Control Auto | authentication port-control auto (1 on) | 0/1 flag | `0` |  | created by: switchport (g1/0/4 back); channel-group 1 mode active |
| Ports > <port> > Switchport Protected | switchport protected (1 on) | 0/1 flag | `0` | `0` = default; `1` = switchport protected (side effect) | switchport protected |
| Ports > <port> > SwitchPort | Layer 2 switchport (1) or routed port (0 = no switchport) | 0/1 flag | `1` | `0` = no switchport (g1/0/4 routed) / make last port routed; `1` = switchport (g1/0/4 back) / default | no switchport (g1/0/4 routed); switchport (g1/0/4 back); make last port routed |
| Ports > <port> > IP Address | IPv4 / IPv6 address | IPv4 address | `0.0.0.0` | `0.0.0.0`, `10.1.1.1`, `172.16.0.1` … | interface vlan 1 management; ip address 10.1.1.1/24 + no shutdown |
| Ports > <port> > Subnet Mask | IPv4 subnet mask | IPv4 address | `0.0.0.0` | `0.0.0.0`, `255.255.255.0`, `255.255.255.252` | interface vlan 1 management; ip address 10.1.1.1/24 + no shutdown |
| Ports > <port> > IPv6 Enable | ipv6 enable on the interface (1 yes) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / make last port routed; `1` = ipv6 enable | ipv6 enable |
| Ports > <port> > Auto Config | ipv6 address autoconfig (1 yes) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / make last port routed; `1` = ipv6 address autoconfig | ipv6 address autoconfig |
| Ports > <port> > Link Local | IPv6 link-local address | text | `0.0.0.0` | `::`, `FE80::1`, `0.0.0.0` | ipv6 address fe80::1 link-local |
| Ports > <port> > Ipv6 Addresses | List of IPv6 address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Ipv6 Address | List of IPv6 address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > mtu | Interface MTU (mtu) | number / code | `1500` | `1476` = interface tunnel 0 (GRE); `1500` = interface vlan 10 SVI / make last port routed | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > ip mtu | IP MTU (ip mtu) | number / code | `1500` | `1300` = ip mtu 1300; `1500` = interface vlan 10 SVI / make last port routed | ip mtu 1300 |
| Ports > <port> > ipv6 mtu | IPv6 MTU (ipv6 mtu), 0 = not set | number / code | `0` | `0` = interface vlan 10 SVI / make last port routed; `1280` = ipv6 mtu 1280 | ipv6 mtu 1280 |
| Ports > <port> > PPP Authentication | Legacy PPP authentication field (stays 2; use PPP > Authentication) | number / code | `2` | `2` = interface vlan 10 SVI / make last port routed | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > DHCP client enable | Interface gets its address by DHCP (ip address dhcp) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / make last port routed; `1` = ip address dhcp (side effect) | ip address dhcp |
| Ports > <port> > IP Unnumberred Port | Interface borrowed by ip unnumbered | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > IPv6 Unnumberred Port | Interface borrowed by ipv6 unnumbered | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > ND Suppressed RA | ipv6 nd ra suppress (1 = RAs suppressed) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / make last port routed; `1` = ipv6 nd ra suppress / interface tunnel 0 (GRE) | ipv6 nd ra suppress |
| Ports > <port> > ND IPv6 DNS Addresses | List of RA DNS server (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > NAT | NAT role of the interface | number / code | `0` | `0` = none / interface vlan 10 SVI; `1` = ip nat inside; `2` = ip nat outside | (see codes) |
| Ports > <port> > IPv6 NAT | ipv6 nat on the interface (NAT64) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / make last port routed; `1` = ipv6 nat | ipv6 nat |
| Ports > <port> > IKEv1 Enable | IKEv1 enabled on the interface | 0/1 flag | `0` | `0` = interface vlan 10 SVI / make last port routed | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > IPv6 NAT Prefix | NAT64 prefix on the interface | text | `0.0.0.0/0-` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Hot Standby | List of HSRP group (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Bandwidth Info | Bandwidth used by routing metrics, kbps (bandwidth / speed) | number / code | `100000` | `100` = interface tunnel 0 (GRE); `512` = bandwidth 512; `100000` = interface vlan 10 SVI / default; `1000000` = make last port routed / make 2nd-last port routed | bandwidth 512 |
| Ports > <port> > Delay | Interface delay, tens of microseconds (delay) | number / code | `1000000` | `10` = make last port routed / make 2nd-last port routed; `2000` = delay 200; `50000` = interface tunnel 0 (GRE); `1000000` = interface vlan 10 SVI / default | delay 200 |
| Ports > <port> > EIGRP Hello Interval | List of EIGRP AS (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > EIGRPV6 Hello Interval | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > RIP Split Horizon | RIP split horizon on (1) / off (0) | 0/1 flag | `1` | `0` = no ip split-horizon (side effect); `1` = interface vlan 10 SVI / make last port routed | no ip split-horizon |
| Ports > <port> > Eigrpv6 Summary Address | List of EIGRPv6 summary (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > EIGRP Summary Addresses | List of EIGRP summary (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Helper Address | List of helper address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Ip Inspect In | CBAC rule applied inbound (ip inspect X in) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Ip Inspect Out | CBAC rule applied outbound | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > OSPF Port Autthentication | OSPF authentication type on the interface (ip ospf authentication ...) | number / code | `4` | `0` = null / ip ospf authentication null; `1` = plain text / ip ospf authentication; `2` = message-digest / ip ospf authentication message-digest; `3` = key-chain; `4` = none configured (default) / interface vlan 10 SVI | ip ospf authentication; ip ospf authentication message-digest; ip ospf authentication null |
| Ports > <port> > OSPF Authentication Key | OSPF plain-text key (ip ospf authentication-key) | text | `(empty)` | `(empty)`, `cisco` | ip ospf authentication-key cisco |
| Ports > <port> > OSPF Authentication Key Type | Encryption type of the OSPF key (0 clear, 7 = service password-encryption) | number / code | `0` | `0` = interface vlan 10 SVI / make last port routed; `7` = service password-encryption (side effect) | service password-encryption |
| Ports > <port> > OSPF Authentication Key Chain | Key chain used for OSPF authentication | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > OSPF Cost | OSPF cost (ip ospf cost, or computed) | number / code | `1` | `1` = interface vlan 10 SVI / make last port routed; `50` = ip ospf cost 50; `195` = bandwidth 512 (side effect); `1000` = interface tunnel 0 (GRE) | ip ospf cost 50 |
| Ports > <port> > OSPF Dead Interval | OSPF dead interval, seconds | number / code | `40` | `20` = ip ospf dead-interval 20; `40` = interface vlan 10 SVI / make last port routed | ip ospf dead-interval 20 |
| Ports > <port> > OSPF Hello Interval | OSPF hello interval, seconds | number / code | `10` | `5` = ip ospf hello-interval 5; `10` = interface vlan 10 SVI / make last port routed | ip ospf hello-interval 5 |
| Ports > <port> > OSPF Message Digest Key | List of key ID (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > RIPv6 | List of RIPng process (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Eigrpv6 | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > OSPFv3 | OSPFv3 settings on the interface (ipv6 ospf X area Y) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > OSPF Priority | OSPF DR priority | 0/1 flag | `1` | `0` = ip ospf priority 0 / interface tunnel 0 (GRE); `1` = interface vlan 10 SVI / make last port routed | ip ospf priority 0 |
| Ports > <port> > Ospf Network Type | OSPF network type | number / code | `5` | `0` = point-to-point / ip ospf network point-to-point; `5` = default (broadcast on Ethernet) / interface vlan 10 SVI | ip ospf network point-to-point; no ip ospf network |
| Ports > <port> > Ips In | IPS rule applied inbound | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Ips Out | IPS rule applied outbound | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Zone Member | Security zone of the interface (zone-member security X) | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > IP Proxy-ARP | Proxy ARP on (1) / off (0) | 0/1 flag | `1` | `0` = no ip proxy-arp (side effect); `1` = interface vlan 10 SVI / make last port routed | no ip proxy-arp |
| Ports > <port> > Crypto Map | Crypto map applied to the interface | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Default IP Address Pool | peer default ip address pool | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Default IPv6 Address Pool | peer default ipv6 pool | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > IP Eigrp Authentication | EIGRP authentication on the interface | text / list (empty by default) | `(empty)` |  | created by: no switchport (g1/0/4 routed); interface vlan 10 SVI |
| Ports > <port> > Port Security > Enabled | Enabled (1) / disabled (0) | 0/1 flag | (appears only when configured) | `1` = switchport port-security | created by: switchport port-security |
| Ports > <port> > Port Security > MAC > 0001.0001.0001 | (meaning inferred from the item name) | MAC address | (appears only when configured) | `0001.0001.0001` | created by: port-security mac-address 0001.0001.0001 |
| Ports > <port> > Port Security > Violation | Port-security violation mode | number / code | (appears only when configured) | `0` = shutdown (default) / switchport port-security; `1` = protect / port-security violation protect; `2` = restrict / port-security violation restrict | port-security violation protect; port-security violation restrict; port-security violation shutdown |
| Ports > <port> > Port Security > Max Secure Mac | switchport port-security maximum | number / code | (appears only when configured) | `1` = switchport port-security; `3` = port-security maximum 3 | port-security maximum 3 |
| Ports > <port> > Port Security > Sticky Enabled | port-security mac-address sticky (1 on) | 0/1 flag | (appears only when configured) | `0` = switchport port-security; `1` = port-security mac-address sticky | port-security mac-address sticky |
| Ports > <port> > Port Security > Sticky MAC | MACs learned by sticky | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: switchport port-security |
| Ports > <port> > Port Security > Aging Time | Port-security aging time, minutes | number / code | (appears only when configured) | `0` = switchport port-security; `10` = port-security aging time 10 | port-security aging time 10 |
| Ports > <port> > Port Keepalive > Keepalive interval | Keepalive interval, ms | number / code | (appears only when configured) | `10000` = make last port routed / make 2nd-last port routed | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > Channel Group | EtherChannel group number | number / code | (appears only when configured) | `1` = channel-group 1 mode active; `2` = channel-group 2 mode passive; `3` = channel-group 3 mode desirable; `4` = channel-group 4 mode auto; `5` = channel-group 5 mode on | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Channel mode | EtherChannel mode | number / code | (appears only when configured) | `1` = active / channel-group 1 mode active; `2` = auto / channel-group 4 mode auto; `3` = desirable / channel-group 3 mode desirable; `4` = on / channel-group 5 mode on; `5` = passive / channel-group 2 mode passive | (see codes) |
| Ports > <port> > Channel protocol | EtherChannel protocol | 0/1 flag | (appears only when configured) | `0` = channel-group 1 mode active / channel-group 2 mode passive | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > PPPOE Enabled | PPPoE server enabled on the interface (pppoe enable group X) | 0/1 flag | (appears only when configured) | `0` = make last port routed / make 2nd-last port routed | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > PPPOE Dial Pool Num List | PPPoE client dial-pool numbers | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > PPPOE Group | BBA group used by pppoe enable | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > dot1x enabled | 802.1X supplicant on a router port | 0/1 flag | (appears only when configured) | `0` = make last port routed / make 2nd-last port routed | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > dot1x username | 802.1X username | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > dot1x password | 802.1X password | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > Keepalive | Keepalive on (1) / off (0) | 0/1 flag | (appears only when configured) | `1` = make last port routed / make 2nd-last port routed | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > Route cef | Routed port with CEF (appears after no switchport) | 0/1 flag | (appears only when configured) | `1` = make last port routed / make 2nd-last port routed | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > Virtual Reassembly | ip virtual-reassembly (1 on) | 0/1 flag | (appears only when configured) | `0` = make last port routed / make 2nd-last port routed | created by: no switchport (g1/0/4 routed); make last port routed |
| Ports > <port> > Ipv6 Addresses > <IPv6 address> > IP Address | IPv4 / IPv6 address | text | (appears only when configured) | `2001:DB8:1::1`, `2001:DB8:2::1` | ipv6 address fe80::1 link-local |
| Ports > <port> > Ipv6 Addresses > <IPv6 address> > Prefix | IPv6 prefix length / prefix | number / code | (appears only when configured) | `64` = ipv6 address 2001:db8:1::1/64 / ipv6 address 2001:db8:2::/64 eui-64 | created by: ipv6 address 2001:db8:1::1/64; ipv6 address 2001:db8:2::/64 eui-64 |
| Ports > <port> > Ipv6 Addresses > <IPv6 address> > Type | IPv6 address type code | number / code | (appears only when configured) | `0` = global unicast / ipv6 address 2001:db8:1::1/64; `1` = anycast; `2` = eui-64 / ipv6 address 2001:db8:2::/64 eui-64; `5` = general-prefix based | (see codes) |
| Ports > <port> > Ipv6 Address > <IPv6 address> > IP Address | IPv4 / IPv6 address | text | (appears only when configured) | `2001:DB8:1::1`, `2001:DB8:2::1` | created by: ipv6 address 2001:db8:1::1/64; ipv6 address 2001:db8:2::/64 eui-64 |
| Ports > <port> > Ipv6 Address > <IPv6 address> > Prefix | IPv6 prefix length / prefix | number / code | (appears only when configured) | `64` = ipv6 address 2001:db8:1::1/64 / ipv6 address 2001:db8:2::/64 eui-64 | created by: ipv6 address 2001:db8:1::1/64; ipv6 address 2001:db8:2::/64 eui-64 |
| Ports > <port> > Ipv6 Address > <IPv6 address> > Type | IPv6 address type code | number / code | (appears only when configured) | `0` = global unicast / ipv6 address 2001:db8:1::1/64; `1` = anycast; `2` = eui-64 / ipv6 address 2001:db8:2::/64 eui-64; `5` = general-prefix based | (see codes) |
| Ports > <port> > DHCPv6 Server > <DHCPv6 pool on the interface> | One entry per DHCPv6 pool on the interface; the value is the entry's text | text | (appears only when configured) | `POOL6` | created by: ipv6 dhcp server POOL6 |
| Ports > <port> > ND IPv6 DNS Addresses > <RA DNS server> | One entry per RA DNS server; the value is the entry's text | text | (appears only when configured) | `2001:DB8::53` | created by: ipv6 nd ra dns server 2001:db8::53 |
| Ports > <port> > Hot Standby > <HSRP group> > Priority  | HSRP priority | number / code | (appears only when configured) | `100` = standby 1 ip 10.1.1.254 / standby 2 ipv6 autoconfig; `110` = standby 1 priority 110 / preempt | standby 1 priority 110 / preempt |
| Ports > <port> > Hot Standby > <HSRP group> > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off / standby 1 ip 10.1.1.254; `1` = standby N preempt / standby 1 priority 110 / preempt | standby 1 priority 110 / preempt |
| Ports > <port> > Hot Standby > <HSRP group> > Virtual IP  | HSRP virtual IP | text | (appears only when configured) | `10.1.1.254`, `FE80::5:73FF:FEA0:2` | created by: standby 1 ip 10.1.1.254; standby 2 ipv6 autoconfig |
| Ports > <port> > EIGRP Hello Interval > <EIGRP AS> | One entry per EIGRP AS; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = ip hello-interval eigrp 10 3 | created by: ip hello-interval eigrp 10 3 |
| Ports > <port> > EIGRPV6 Hello Interval > <EIGRPv6 AS> | One entry per EIGRPv6 AS; the value is the entry's text | number / code | (appears only when configured) | `3` = ipv6 hello-interval eigrp 20 3 | created by: ipv6 hello-interval eigrp 20 3 |
| Ports > <port> > Eigrpv6 Summary Address > <EIGRPv6 summary> > 2001:DB8::/32 | (meaning inferred from the item name) | text | (appears only when configured) | `2001:DB8::/32` | created by: ipv6 summary-address eigrp 20 2001:db8::/32 |
| Ports > <port> > EIGRP Summary Addresses > <EIGRP summary> > 10.0.0.0 255.0.0.0 5 | (meaning inferred from the item name) | text | (appears only when configured) | `10.0.0.0 255.0.0.0 5` | created by: ip summary-address eigrp 10 10.0.0.0/8 |
| Ports > <port> > Helper Address > <helper address> | One entry per helper address; the value is the entry's text | IPv4 address | (appears only when configured) | `10.9.9.9` | created by: ip helper-address 10.9.9.9 |
| Ports > <port> > OSPF Message Digest Key > <key ID> | One entry per key ID; the value is the entry's text | 0/1 flag | (appears only when configured) | `1` = ip ospf message-digest-key 1 md5 cisco | created by: ip ospf message-digest-key 1 md5 cisco |
| Ports > <port> > RIPv6 > <RIPng process> | One entry per RIPng process; the value is the entry's text | 0/1 flag | (appears only when configured) | `1` = ipv6 rip RIPNG enable | created by: ipv6 rip RIPNG enable |
| Ports > <port> > Eigrpv6 > <EIGRPv6 AS> | One entry per EIGRPv6 AS; the value is the entry's text | number / code | (appears only when configured) | `20` = ipv6 eigrp 20 | created by: ipv6 eigrp 20 |
| Ports > <port> > OSPFv3 > OSPFv3 Process ID | OSPFv3 process | 0/1 flag | (appears only when configured) | `1` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv3 Area ID | OSPFv3 area | 0/1 flag | (appears only when configured) | `0` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv3 Instance ID | OSPFv3 instance | 0/1 flag | (appears only when configured) | `0` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv3 Priority | OSPFv3 priority | 0/1 flag | (appears only when configured) | `1` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv3 Dead Interval | OSPFv3 dead interval | number / code | (appears only when configured) | `40` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv3 Hello Interval | OSPFv3 hello interval | number / code | (appears only when configured) | `10` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv3 cost | OSPFv3 cost | number / code | (appears only when configured) | `195` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > OSPFv3 > OSPFv6 Network Type | OSPFv3 network type | number / code | (appears only when configured) | `5` = ipv6 ospf 1 area 0 | created by: ipv6 ospf 1 area 0 |
| Ports > <port> > Service Policy Output | QoS policy applied outbound (service-policy output) | text | (appears only when configured) | `QOS` | created by: service-policy output QOS on interface |
| Ports > <port> > IP Eigrp Authentication > Autonomous-System > MD5 | EIGRP MD5 authentication (1 on) | 0/1 flag | (appears only when configured) | `1` = ip authentication mode eigrp 10 md5 + key-chain | created by: ip authentication mode eigrp 10 md5 + key-chain |
| Ports > <port> > IP Eigrp Authentication > Autonomous-System > Keychain | EIGRP key chain | text | (appears only when configured) | `KC` | created by: ip authentication mode eigrp 10 md5 + key-chain |
| Ports > <port> > PPP > Authentication | PPP authentication | number / code | (appears only when configured) | `0` = none; `1` = chap; `2` = pap; `3` = pap chap; `4` = chap pap | (see codes) |
| Ports > <port> > PPP > PPP PAP Sent Username | ppp pap sent-username | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > PPP > PPP PAP Password | PAP password | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > PPP > PPP CHAP Hostname | ppp chap hostname | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > PPP > PPP CHAP Password | ppp chap password | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > Port number | Tunnel port number | number / code | (appears only when configured) | `35` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Source | Tunnel source interface/address | text | (appears only when configured) | `GigabitEthernet1/0/28` | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Destination | Tunnel destination / exporter destination | IPv4 address | (appears only when configured) | `203.0.113.2` | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Mode | Tunnel mode (gre ip, ...) | text | (appears only when configured) | `gre ip` | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Trunk VLANs | List of allowed VLAN range (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: switchport trunk allowed vlan none |
| Ports > <port> > Port Security > MAC | Static secure MAC addresses | text / list (empty by default) | (appears only when configured) |  | created by: switchport port-security |

## Custom Variables

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Variables > PT_MODEL | Custom variable: model name | text | `IE-9320` |  |  |
| Custom Variables > PT_VERSION | Custom variable: model version | text | `17.12.1` |  |  |

## Physical Location

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Physical Location | Location path in the physical workspace (city, building, closet, rack) | text | `Intercity,Home City,Corporate Office,Main Wir…` |  |  |

## Enable Secret

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Enable Secret | enable secret (hashed) | text | `$9$J19FIAftPZf7c3$Ydz.5AUV7UfHjYKgsQXebjOgMxu…` | `$1$mERr$9cTjUIEqNGurQiFU.ZeCi1` | enable secret class |

## Trap Debug

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Trap Debug | Syslog trap severity (logging trap) | number / code | `6` | `0` = emergencies / logging trap emergencies; `1` = alerts / logging trap alerts; `2` = critical / logging trap critical; `3` = errors / logging trap errors; `4` = warnings / logging trap warnings; `5` = notifications / logging trap notifications; `6` = informational (default) / logging trap informational; `7` = debugging / logging trap debugging | logging trap emergencies; logging trap alerts; logging trap critical |

## Logging

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Logging > Service timestamp debug | service timestamps debug (1 on) | 0/1 flag | `1` | `0` = no service timestamps debug; `1` = default | no service timestamps debug |
| Logging > Service timestamp log | service timestamps log (1 on) | 0/1 flag | `1` | `0` = no service timestamps log; `1` = default | no service timestamps log |
| Logging > Logging console | logging console (1 on) | 0/1 flag | `1` | `0` = no logging console; `1` = no logging on / default | no logging console; no logging on |
| Logging > Logging buffered | logging buffered size, bytes | number / code | `4096` | `4096` = default; `8192` = logging buffered 8192 | logging buffered 8192 |
| Logging > Logging On | logging on (1 on) | 0/1 flag | `1` | `0` = no logging console; `1` = no logging on / default | no logging console; no logging on |

## Host Name

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Host Name | Device hostname | text | `Switch` | `R1` | hostname R1 |

## Console

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Console > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | text / list (empty by default) | `(empty)` |  |  |
| Console > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | text / list (empty by default) | `(empty)` |  |  |
| Console > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | text / list (empty by default) | `(empty)` |  |  |
| Console > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | text / list (empty by default) | `(empty)` |  |  |
| Console > Port Type | Port media code: 5 or 6 = fiber (see the reference's Port Type codes) | number / code | `0` | `2` = copper Ethernet (10 Mb); `3` = copper FastEthernet; `4` = copper GigabitEthernet; `5` = FIBER FastEthernet; `6` = FIBER GigabitEthernet; `7` = serial; `16` = port-channel (EtherChannel); `17` = VLAN interface; `25` = tunnel; `29` = Virtual-Access | (see codes) |
| Console > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | number / code | `14400000` |  |  |
| Console > Link to  | Device/port this port is cabled to | text / list (empty by default) | `(empty)` |  |  |
| Console > LLDP Transmit | LLDP transmit on this port (1 on, 0 = no lldp transmit) | 0/1 flag | `1` |  |  |
| Console > LLDP Receive | LLDP receive on this port (1 on, 0 = no lldp receive) | 0/1 flag | `1` |  |  |

## USB Console

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| USB Console > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | text / list (empty by default) | `(empty)` |  |  |
| USB Console > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | text / list (empty by default) | `(empty)` |  |  |
| USB Console > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | text / list (empty by default) | `(empty)` |  |  |
| USB Console > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | text / list (empty by default) | `(empty)` |  |  |
| USB Console > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | 0/1 flag | `1` |  |  |
| USB Console > Port Type | Port media code: 5 or 6 = fiber (see the reference's Port Type codes) | number / code | `44` | `2` = copper Ethernet (10 Mb); `3` = copper FastEthernet; `4` = copper GigabitEthernet; `5` = FIBER FastEthernet; `6` = FIBER GigabitEthernet; `7` = serial; `16` = port-channel (EtherChannel); `17` = VLAN interface; `25` = tunnel; `29` = Virtual-Access | (see codes) |
| USB Console > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | number / code | `14400000` |  |  |
| USB Console > Description | Interface description | text / list (empty by default) | `(empty)` |  |  |
| USB Console > Link to  | Device/port this port is cabled to | text / list (empty by default) | `(empty)` |  |  |
| USB Console > Tx Ring Limit | tx-ring-limit value | number / code | `10` |  |  |
| USB Console > LLDP Transmit | LLDP transmit on this port (1 on, 0 = no lldp transmit) | 0/1 flag | `1` |  |  |
| USB Console > LLDP Receive | LLDP receive on this port (1 on, 0 = no lldp receive) | 0/1 flag | `1` |  |  |
| USB Console > Port Up | Line protocol up (1) or down (0) | 0/1 flag | `0` |  |  |

## Startup Config

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Startup Config | Number of lines in the saved startup-config (0 = never saved / erased). Set by copy running-config startup-config; the saved lines are under IOS Configuration > Startup Configuration > LINES | number / code | `123` |  |  |

## CDP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| CDP > CDP Enabled | CDP on (1) / off (0) (cdp enable / cdp run) | 0/1 flag | `1` | `0` = no cdp run; `1` = cdp run / default | no cdp run; cdp run |

## DNS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DNS > IP Domain Name | ip domain-name | text | `(empty)` | `ccna.com` | ip domain-name ccna.com |
| DNS > IP Domain Lookup | ip domain-lookup (1 on, 0 = no ip domain-lookup) | 0/1 flag | `1` | `0` = no ip domain-lookup; `1` = default | no ip domain-lookup |
| DNS > IP Name Server | DNS server (ip name-server) | IPv4 address | `0.0.0.0` | `8.8.8.8` | ip name-server 8.8.8.8 |
| DNS > IPv6 Name Server | IPv6 DNS server | text | `0.0.0.0` | `2001:4860::8888` | ip name-server 2001:4860::8888 (v6) |
| DNS > IP	Host Header | List of static host entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DNS > IPv6 Host Header | List of static IPv6 host entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DNS > IP	Host Header > <static host entry> | One entry per static host entry; the value is the entry's text | IPv4 address | (appears only when configured) | `10.5.5.5` | created by: ip host www 10.5.5.5 |

## LICENSES

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| LICENSES > <license package> > LICENSE DISABLED | License state code for this technology package | number / code | `2`, `0` |  |  |
| LICENSES > <license package> > TECH PACKAGE | Technology package name | text | `ipbasek9`, `securityk9`, `datak9` |  |  |
| LICENSES > <license package> > LICENSE MODULE | License module name | text / list (empty by default) | `(empty)` |  |  |

## Console Line

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Console Line > Speed | Line speed, baud | number / code | `9600` | `9600` = default; `19200` = console speed 19200 | console speed 19200 |
| Console Line > Data Bits | Data bits | number / code | `8` | `7` = console databits 7; `8` = default | console databits 7 |
| Console Line > Parity | Parity | number / code | `2` | `0` = even / console parity even; `1` = mark / console parity mark; `2` = none / console parity none; `3` = odd / console parity odd; `4` = space / console parity space | console parity even; console parity odd; console parity mark |
| Console Line > Stop Bits | Stop bits | number / code | `1` | `1` = console stopbits 1 / default; `2` = console stopbits 2 | console stopbits 2; console stopbits 1.5; console stopbits 1 |
| Console Line > Flow Control | Flow control | number / code | `0` | `0` = console flowcontrol none / default; `1` = console flowcontrol hardware; `2` = console flowcontrol software | console flowcontrol hardware; console flowcontrol software; console flowcontrol none |
| Console Line > Transport Input | Allowed inbound protocols (transport input), bitmask | number / code | `2147483647` | `0` = none; `1` = telnet; `2` = ssh; `2147483647` = all | (see codes) |
| Console Line > Transport Output | Allowed outbound protocols (transport output), bitmask | number / code | `2147483647` | `0` = console transport output none; `2147483647` = default | console transport output none |
| Console Line > History Size | Command history size | number / code | `10` | `10` = default; `50` = console history size 50 | console history size 50 |
| Console Line > MOTD Banner | Show MOTD banner on this line (1 yes, 0 = no motd-banner) | 0/1 flag | `1` | `0` = console no motd-banner; `1` = default | console no motd-banner |
| Console Line > Login | Login method on the line | number / code | `0` | `0` = no login / default; `1` = login (password) / dot1x system-auth-control (side effect); `2` = login local | (see codes) |
| Console Line > Password | Password | text | `(empty)` | `cisco` | console password cisco |
| Console Line > AAA Method List Name | AAA login list on the line (login authentication X) | text / list (empty by default) | `(empty)` |  |  |
| Console Line > AAA Accounting Exec | AAA accounting list on the line (accounting exec X) | text / list (empty by default) | `(empty)` |  |  |
| Console Line > Session Limit | session-limit | number / code | `0` | `0` = default; `3` = console session-limit 3 | console session-limit 3 |
| Console Line > Access Class In | IPv4 ACL on the line inbound (access-class X in) | number / code | `(empty)` | `10` = console access-class 10 in | console access-class 10 in |
| Console Line > Access Class Out | IPv4 ACL on the line outbound | text / list (empty by default) | `(empty)` |  |  |
| Console Line > Exec-timeout | exec-timeout, milliseconds (5 min 30 s = 330000; 0 = never) | number / code | `600000` | `0` = console exec-timeout 0 0; `330000` = console exec-timeout 5 30; `600000` = default | console exec-timeout 5 30; console exec-timeout 0 0 |
| Console Line > Logging Synch | logging synchronous (1 on) | 0/1 flag | `0` | `0` = default; `1` = console logging synchronous | console logging synchronous |
| Console Line > Privilege Level | privilege level on the line | number / code | `1` | `1` = default; `15` = console privilege level 15 | console privilege level 15 |
| Console Line > IPv6 Access-class In | IPv6 ACL on the line inbound | text / list (empty by default) | `(empty)` |  |  |
| Console Line > IPv6 Access-class Out | IPv6 ACL on the line outbound | text / list (empty by default) | `(empty)` |  |  |

## VTY Lines

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| VTY Lines > <line> > Speed | Line speed, baud | number / code | `9600` | `9600` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Data Bits | Data bits | number / code | `8` | `8` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Parity | Parity | number / code | `2` | `0` = even; `1` = mark; `2` = none / vty 5 15 login local (extra lines); `3` = odd; `4` = space | (see codes) |
| VTY Lines > <line> > Stop Bits | Stop bits | number / code | `2` | `2` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Flow Control | Flow control | 0/1 flag | `0` | `0` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Transport Input | Allowed inbound protocols (transport input), bitmask | number / code | `2147483647` | `0` = none / vty transport input none; `1` = telnet / vty transport input telnet; `2` = ssh / vty transport input ssh; `2147483647` = all / vty transport input all | vty transport input none; vty transport input telnet; vty transport input ssh |
| VTY Lines > <line> > Transport Output | Allowed outbound protocols (transport output), bitmask | number / code | `2147483647` | `0` = vty transport output none / vty transport output none (side effect); `1` = vty transport output telnet / vty transport output telnet (side effect); `2` = vty transport output ssh / vty transport output ssh (side effect); `2147483647` = vty transport output all / vty transport output all (side effect) | vty transport output none; vty transport output telnet; vty transport output ssh |
| VTY Lines > <line> > History Size | Command history size | number / code | `10` | `10` = vty 5 15 login local (extra lines) / default; `20` = vty history size 20 / vty history size 20 (side effect) | vty history size 20 |
| VTY Lines > <line> > MOTD Banner | Show MOTD banner on this line (1 yes, 0 = no motd-banner) | 0/1 flag | `1` | `1` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Login | Login method on the line | number / code | `1` | `0` = no login / vty no login; `1` = login (password) / vty 5 15 login local (extra lines); `2` = login local | vty no login |
| VTY Lines > <line> > Password | Password | text | `(empty)` | `cisco`, `(empty)` | vty password cisco + login |
| VTY Lines > <line> > AAA Method List Name | AAA login list on the line (login authentication X) | text | `(empty)` | `VTY`, `(empty)` | vty login authentication VTY |
| VTY Lines > <line> > AAA Accounting Exec | AAA accounting list on the line (accounting exec X) | text | `(empty)` | `default`, `(empty)` | vty accounting exec default |
| VTY Lines > <line> > Session Limit | session-limit | 0/1 flag | `0` | `0` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Access Class In | IPv4 ACL on the line inbound (access-class X in) | number / code | `(empty)` | `10` = vty access-class 10 in / vty access-class 10 in (side effect) | vty access-class 10 in |
| VTY Lines > <line> > Access Class Out | IPv4 ACL on the line outbound | text / list (empty by default) | `(empty)` |  | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Exec-timeout | exec-timeout, milliseconds (5 min 30 s = 330000; 0 = never) | number / code | `600000` | `600000` = vty 5 15 login local (extra lines) / default | created by: vty 5 15 login local (extra lines) |
| VTY Lines > <line> > Logging Synch | logging synchronous (1 on) | 0/1 flag | `0` | `0` = vty 5 15 login local (extra lines) / default; `1` = vty logging synchronous / vty logging synchronous (side effect) | vty logging synchronous |
| VTY Lines > <line> > Privilege Level | privilege level on the line | number / code | `1` | `1` = vty 5 15 login local (extra lines) / default; `15` = vty privilege level 15 / vty privilege level 15 (side effect) | vty privilege level 15 |
| VTY Lines > <line> > IPv6 Access-class In | IPv6 ACL on the line inbound | text | `(empty)` | `V6`, `(empty)` | vty ipv6 access-class V6 in |
| VTY Lines > <line> > IPv6 Access-class Out | IPv6 ACL on the line outbound | text / list (empty by default) | `(empty)` |  | created by: vty 5 15 login local (extra lines) |

## Banner login

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Banner login | banner login text | text | `(empty)` | `Login` | banner login #Login# |

## Banner motd

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Banner motd | banner motd text | text | `(empty)` | `Authorized` | banner motd #Authorized# |

## Enable Password

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Enable Password | enable password | text | `(empty)` | `0822455D0A16` | enable password cisco |

## Service Password Encryption

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Service Password Encryption | service password-encryption (1 on) | 0/1 flag | `0` | `0` = default; `1` = service password-encryption | service password-encryption |

## Security Password Min-Length

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Security Password Min-Length | security passwords min-length | 0/1 flag | `0` |  |  |

## Clock Timezone

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Clock Timezone | clock timezone | text | `(empty)` | `EST` | clock timezone EST -5 |

## Boot System

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Boot System | List of boot system entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Boot System > <boot system entry> | One entry per boot system entry; the value is the entry's text | text | (appears only when configured) | `flash flash:c8000be-mono-universalk9.17.06.03…` | created by: boot system flash:image.bin |

## IP Domain Name

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| IP Domain Name | ip domain-name | text | `(empty)` | `ccna.com` | ip domain-name ccna.com |

## Flash Files

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Flash Files > <flash file> | One entry per flash file; the value is the entry's text | text | `ie9k_iosxe.17.12.01.SPA.bin`, `sigdef-category.xml`, `sigdef-default.xml` | `ie9k_iosxe.17.12.01.SPA.bin`, `sigdef-category.xml`, `sigdef-default.xml` … | created by: vlan 10 name SALES |

## Static MAC

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Static MAC | List of static MAC entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## NTP Client

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NTP Client > NTP Authenticate | ntp authenticate (1 on) | 0/1 flag | `0` | `0` = default; `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP Client > Update Calendar | ntp update-calendar (1 on) | 0/1 flag | `0` | `0` = default; `1` = ntp update-calendar | ntp update-calendar |
| NTP Client > Authentication Keys | List of NTP key (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NTP Client > Trusted Keys | ntp trusted-key | text / list (empty by default) | `(empty)` |  |  |
| NTP Client > NTP Server Information | NTP server | text / list (empty by default) | `(empty)` |  |  |
| NTP Client > Authentication Keys > <NTP key> > Name | Name | 0/1 flag | (appears only when configured) | `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | created by: ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP Client > Authentication Keys > <NTP key> > Password | Password | text | (appears only when configured) | `0822455D0A16` | created by: ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP Client > Trusted Keys > Key | Key / key ID | 0/1 flag | (appears only when configured) | `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | created by: ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP Client > NTP Server Information > Address | Address | IPv4 address | (appears only when configured) | `10.9.9.9` | created by: ntp server 10.9.9.9 |
| NTP Client > NTP Server Information > Key | Key / key ID | 0/1 flag | (appears only when configured) | `0` = ntp server 10.9.9.9; `1` = ntp server 10.9.9.9 key 1 | ntp server 10.9.9.9 key 1 |

## NTP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NTP > NTP Authenticate | ntp authenticate (1 on) | 0/1 flag | `0` | `0` = default; `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP > Update Calendar | ntp update-calendar (1 on) | 0/1 flag | `0` | `0` = default; `1` = ntp update-calendar | ntp update-calendar |
| NTP > Authentication Keys | List of NTP key (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NTP > Trusted Keys | ntp trusted-key | text / list (empty by default) | `(empty)` |  |  |
| NTP > NTP Server Information | NTP server | text / list (empty by default) | `(empty)` |  |  |
| NTP > Master | ntp master stratum (0 = off) | 0/1 flag | `0` | `0` = default; `1` = ntp master 3 | ntp master 3 |
| NTP > Authentication Keys > <NTP key> > Name | Name | 0/1 flag | (appears only when configured) | `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | created by: ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP > Authentication Keys > <NTP key> > Password | Password | text | (appears only when configured) | `MDgyMjQ1NUQwQTE2` | created by: ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP > Trusted Keys > Key | Key / key ID | 0/1 flag | (appears only when configured) | `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | created by: ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP > NTP Server Information > Address0 | NTP server address | IPv4 address | (appears only when configured) | `10.9.9.9` | created by: ntp server 10.9.9.9 |
| NTP > NTP Server Information > Key0 | NTP server key ID | 0/1 flag | (appears only when configured) | `0` = ntp server 10.9.9.9; `1` = ntp server 10.9.9.9 key 1 | ntp server 10.9.9.9 key 1 |

## SysLog

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| SysLog > Server Addresses | List of syslog server (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| SysLog > Server Addresses > <syslog server> | One entry per syslog server; the value is the entry's text | IPv4 address | (appears only when configured) | `10.9.9.9` | created by: logging host 10.9.9.9 |

## User Names

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| User Names | List of local user (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| User Names > <local user> | One entry per local user; the value is the entry's text | text | (appears only when configured) | `bob cisco`, `admin $1$mERr$hx5rVt7rPNoS4wqbXKX7m0` | username bob password cisco |

## AAA

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| AAA > Authentication | PPP authentication | text / list (empty by default) | `(empty)` |  |  |
| AAA > New-model | aaa new-model (1 on) | 0/1 flag | `0` | `0` = default; `1` = dot1x system-auth-control (side effect) | dot1x system-auth-control |
| AAA > Authorization | List of AAA authorization list (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| AAA > Accounting | List of AAA accounting list (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| AAA > Authentication > <AAA authentication list> | One entry per AAA authentication list; the value is the entry's text | text | (appears only when configured) | `aaa authentication login TAC group tacacs+ lo…`, `aaa authentication login VTY group radius loc…`, `aaa authentication login default local ` | aaa authentication login VTY group radius local; aaa authentication login TAC group tacacs+ local |
| AAA > Authorization > <AAA authorization list> | One entry per AAA authorization list; the value is the entry's text | text | (appears only when configured) | `aaa authorization exec default local` | created by: aaa authorization exec default local |
| AAA > Accounting > <AAA accounting list> | One entry per AAA accounting list; the value is the entry's text | text | (appears only when configured) | `aaa accounting exec default start-stop group …` | created by: aaa accounting exec default start-stop group radius |

## TACACS Client

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| TACACS Client > TACACS Server Hosts | List of TACACS+ server (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| TACACS Client > TACACS server key | Global TACACS+ key | text | `(empty)` | `globaltac` | tacacs-server key global |
| TACACS Client > TACACS Server Hosts > <TACACS+ server> | One entry per TACACS+ server; the value is the entry's text | text | (appears only when configured) | `tacacs-server host 10.9.9.12 key tackey` | created by: tacacs-server host + key |

## RADIUS Client

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| RADIUS Client > RADIUS Server Hosts | List of RADIUS server (legacy command) (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| RADIUS Client > RADIUS Servers | List of RADIUS server (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| RADIUS Client > RADIUS server key | Global RADIUS key | text | `(empty)` | `globalrad` | radius-server key global |
| RADIUS Client > RADIUS Server Hosts > <RADIUS server (legacy command)> | One entry per RADIUS server (legacy command); the value is the entry's text | text | (appears only when configured) | `radius-server host 10.9.9.10 auth-port 1812 k…` | created by: radius-server host + key (legacy) |
| RADIUS Client > RADIUS Servers > <RADIUS server> > RADIUS Server Name | RADIUS server name | text | (appears only when configured) | `10.9.9.10`, `RS1`, `10.9.9.11` | created by: radius-server host + key (legacy); radius server R1 (new style) |
| RADIUS Client > RADIUS Servers > <RADIUS server> > RADIUS Server Address | RADIUS server address | IPv4 address | (appears only when configured) | `10.9.9.10`, `10.9.9.11` | created by: radius-server host + key (legacy); radius server R1 (new style) |
| RADIUS Client > RADIUS Servers > <RADIUS server> > RADIUS Server Auth Port | RADIUS authentication port | number / code | (appears only when configured) | `1812` = radius-server host + key (legacy) / radius server R1 (new style) | created by: radius-server host + key (legacy); radius server R1 (new style) |
| RADIUS Client > RADIUS Servers > <RADIUS server> > RADIUS Server Encryption Key | RADIUS key | text | (appears only when configured) | `radkey`, `radkey2` | created by: radius-server host + key (legacy); radius server R1 (new style) |

## Algorithm Settings

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Algorithm Settings > CBAC > Half-Open Session Multiplier | CBAC half-open session multiplier | 0/1 flag | `1` |  |  |
| Algorithm Settings > TCP > Maximum Number of Connections | Max TCP connections | number / code | `100` |  |  |
| Algorithm Settings > TCP > Maximum Number of Open Sessions | Max open TCP sessions | number / code | `1000` |  |  |

## Login Options

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Login Options > Login On Success | login on-success log (1 on) | 0/1 flag | `0` | `0` = default; `1` = login on-success log | login on-success log |
| Login Options > Login On Failure | login on-failure log (1 on) | 0/1 flag | `0` | `0` = default; `1` = login on-failure log | login on-failure log |
| Login Options > Blocking > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `0` | `0` = default; `1` = login block-for 60 attempts 3 within 30 | login block-for 60 attempts 3 within 30 |
| Login Options > Blocking > Duration | login block-for seconds | number / code | `0` | `0` = default; `60` = login block-for 60 attempts 3 within 30 | login block-for 60 attempts 3 within 30 |
| Login Options > Blocking > Attempts | login attempts before blocking | number / code | `0` | `0` = default; `3` = login block-for 60 attempts 3 within 30 | login block-for 60 attempts 3 within 30 |
| Login Options > Blocking > Period | login within seconds | number / code | `0` | `0` = default; `30` = login block-for 60 attempts 3 within 30 | login block-for 60 attempts 3 within 30 |

## FTP Username

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| FTP Username | ip ftp username | text | `(empty)` | `ftpuser` | ip ftp username / password |

## FTP Password

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| FTP Password | ip ftp password | text | `(empty)` | `ftppass` | ip ftp username / password |

## FTP Passive

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| FTP Passive | ip ftp passive (1 on) | 0/1 flag | `1` |  |  |

## Security

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Security > Crypto Key | RSA key pair exists (1 yes) | 0/1 flag | `0` | `0` = default; `1` = crypto key generate rsa modulus 1024 | crypto key generate rsa modulus 1024 |
| Security > Boot Config | secure boot-config archive file | text / list (empty by default) | `(empty)` |  |  |
| Security > Boot Image | secure boot-image file | text / list (empty by default) | `(empty)` |  |  |
| Security > Modulus Bits | RSA modulus size | number / code | `0` | `0` = default; `1024` = crypto key generate rsa modulus 1024; `2048` = crypto key generate rsa modulus 2048 | crypto key generate rsa modulus 1024; crypto key generate rsa modulus 2048 |

## SSH Server

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| SSH Server > SSH Server Version | ip ssh version (0 = not set) | number / code | `0` | `0` = not set / default; `1` = version 1 / ip ssh version 1; `2` = version 2 / ip ssh version 2 | ip ssh version 2; ip ssh version 1; ip ssh version 2 (back) |
| SSH Server > SSH Server Authentication-retries | ip ssh authentication-retries | number / code | `3` | `2` = ip ssh authentication-retries 2; `3` = default | ip ssh authentication-retries 2 |
| SSH Server > SSH Server Timeout | ip ssh time-out, seconds | number / code | `120` | `60` = ip ssh time-out 60; `120` = default | ip ssh time-out 60 |

## LLDP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| LLDP > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `0` | `0` = default; `1` = lldp run | lldp run |

## Routes

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Routes > Static Routes | List of static route (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routes > Static RoutesV2 | List of static route (v2 format) (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routes > Default Networks | List of default network (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routes > IP Routing | ip routing (1 on) | 0/1 flag | `0` | `0` = no ip routing / default; `1` = make last port routed (side effect) / ip routing | no ip routing; ip routing |
| Routes > IP Cef | ip cef (1 on) | 0/1 flag | `0` |  |  |
| Routes > IP Default-gateway | ip default-gateway | IPv4 address | `0.0.0.0` | `10.1.1.2` | ip default-gateway 10.1.1.2 |
| Routes > Forward Protocols > <forwarded UDP protocol> | One entry per forwarded UDP protocol; the value is the entry's text | text | `time`, `tacacs`, `domain` … |  |  |
| Routes > Static Routes > <static route> | One entry per static route; the value is the entry's text | text | (appears only when configured) | `0.0.0.0-0-10.1.1.2-0`, `192.168.5.0-24-GigabitEthernet1/0/28-0`, `192.168.6.0-24-GigabitEthernet1/0/28-0` | created by: ip route 0.0.0.0/0 10.1.1.2; ip route 192.168.5.0/24 exit-interface AD 5 |
| Routes > Static RoutesV2 > <static route (v2 format)> | One entry per static route (v2 format); the value is the entry's text | text | (appears only when configured) | `0.0.0.0-0-10.1.1.2-0-1`, `192.168.5.0-24-GigabitEthernet1/0/28-0-5`, `192.168.6.0-24-GigabitEthernet1/0/28-0-1` | created by: ip route 0.0.0.0/0 10.1.1.2; ip route 192.168.5.0/24 exit-interface AD 5 |
| Routes > Default Networks > <default network> | One entry per default network; the value is the entry's text | IPv4 address | (appears only when configured) | `10.0.0.0` | created by: ip default-network 10.0.0.0 |

## Routesv6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Routesv6 > Ipv6 Unicast Routing | ipv6 unicast-routing (1 on) | 0/1 flag | `0` | `0` = default; `1` = ipv6 rip RIPNG enable (side effect) | ipv6 rip RIPNG enable |
| Routesv6 > Static Routes | List of static route (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routesv6 > Static RoutesV2 | List of static route (v2 format) (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routesv6 > Default Networks | List of default network (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routesv6 > Static Routes > <static route> | One entry per static route; the value is the entry's text | text | (appears only when configured) | `::-0-2001:DB8:1::2-0`, `2001:DB8:9::-64-GigabitEthernet1/0/28-0` | created by: ipv6 route ::/0 2001:db8:1::2; ipv6 route 2001:db8:9::/64 exit-interface |
| Routesv6 > Static RoutesV2 > <static route (v2 format)> | One entry per static route (v2 format); the value is the entry's text | text | (appears only when configured) | `::-0-2001:DB8:1::2-0-1`, `2001:DB8:9::-64-GigabitEthernet1/0/28-0-1` | created by: ipv6 route ::/0 2001:db8:1::2; ipv6 route 2001:db8:9::/64 exit-interface |

## DHCP Snooping

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Snooping > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp snooping | ip dhcp snooping |
| DHCP Snooping > MAC Address | MAC address in use (mac-address overrides the BIA) | 0/1 flag | `1` | `0` = no ip dhcp snooping verify mac-address; `1` = default | no ip dhcp snooping verify mac-address |
| DHCP Snooping > Option 82 Inserted | DHCP snooping inserts option 82 (1 yes) | 0/1 flag | `1` | `0` = no ip dhcp snooping information option; `1` = default | no ip dhcp snooping information option |
| DHCP Snooping > Option 82 Trusted | ip dhcp snooping information option allow-untrusted (1 yes) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp snooping information option allow-untrusted | ip dhcp snooping information option allow-untrusted |
| DHCP Snooping > VLANs | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCP Snooping > VLANs > <VLAN> | One entry per VLAN; the value is the entry's text | 0/1 flag | (appears only when configured) | `1` = ip dhcp snooping vlan 1 | created by: ip dhcp snooping vlan 1 |

## Dynamic Arp Inspection

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Dynamic Arp Inspection > DAI Vlans | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Dynamic Arp Inspection > DAI Validate > Src-Mac | ip arp inspection validate src-mac (1 on) | 0/1 flag | `0` | `0` = ip arp inspection validate dst-mac / default; `1` = ip arp inspection validate src-mac / ip arp inspection validate src-mac dst-mac ip | ip arp inspection validate src-mac; ip arp inspection validate dst-mac; ip arp inspection validate src-mac dst-mac ip |
| Dynamic Arp Inspection > DAI Validate > Dst-Mac | ip arp inspection validate dst-mac (1 on) | 0/1 flag | `0` | `0` = ip arp inspection validate ip / default; `1` = ip arp inspection validate dst-mac / ip arp inspection validate src-mac dst-mac ip | ip arp inspection validate dst-mac; ip arp inspection validate ip; ip arp inspection validate src-mac dst-mac ip |
| Dynamic Arp Inspection > DAI Validate > Ip | ip arp inspection validate ip (1 on) | 0/1 flag | `0` | `0` = default; `1` = ip arp inspection validate ip | ip arp inspection validate ip |
| Dynamic Arp Inspection > DAI Validate > Ip Allow Zeros | validate ip allow zeros (1 on) | 0/1 flag | `0` | `0` = ip arp inspection validate src-mac dst-mac ip / default; `1` = ip arp inspection validate ip allow zeros | ip arp inspection validate ip allow zeros; ip arp inspection validate src-mac dst-mac ip |
| Dynamic Arp Inspection > DAI Ports | List of port (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Dynamic Arp Inspection > DAI Vlans > <VLAN> | One entry per VLAN; the value is the entry's text | 0/1 flag | (appears only when configured) | `1` = ip arp inspection vlan 1 | created by: ip arp inspection vlan 1 |
| Dynamic Arp Inspection > DAI Ports > <port> > Trusted | ip arp inspection trust (1 trusted) | 0/1 flag | (appears only when configured) | `1` = ip arp inspection trust | created by: ip arp inspection trust |

## RIP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| RIP > Version | RIP version (0 = not set: sends v1, receives v1/v2) | number / code | `0` | `0` = default; `1` = rip version 1; `2` = rip version 2 / rip version 2 (back) | rip version 2; rip version 1; rip version 2 (back) |
| RIP > Distances > <distance> | One entry per distance; the value is the entry's text | number / code | `120` | `100` = rip distance 100; `120` = default | rip distance 100 |
| RIP > Auto Summary | auto-summary (1 on) | 0/1 flag | `1` | `0` = rip no auto-summary; `1` = default | rip no auto-summary |
| RIP > Default Information Originate | default-information originate (1 on) | 0/1 flag | `0` | `0` = default; `1` = rip default-information originate | rip default-information originate |
| RIP > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| RIP > Timers | Timers (update invalid holddown flush, ms) | text | `30000 180000 180000 240000 0` | `10000 60000 60000 80000 1` | rip timers basic 10 60 60 80 |
| RIP > Networks | List of network statement (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| RIP > Passive Interface > <interface> | One entry per interface; the value is the entry's text | 0/1 flag | `0` | `0` = interface tunnel 0 (GRE) / default; `1` = rip passive-interface / rip passive-interface default | rip passive-interface; rip passive-interface default |
| RIP > Redistribution > <redistributed source> | One entry per redistributed source; the value is the entry's text | text | (appears only when configured) | `Static` | created by: rip redistribute static |
| RIP > Networks > <network statement> | One entry per network statement; the value is the entry's text | IPv4 address | (appears only when configured) | `10.0.0.0` | created by: router rip |

## BGP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| BGP > Autonomous System | BGP AS number | number / code | `0` | `0` = default; `65001` = router bgp 65001 basics | router bgp 65001 basics |
| BGP > Distances | List of distance (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| BGP > Router ID | Router ID | IPv4 address | `0.0.0.0` | `1.1.1.1` | router bgp 65001 basics |
| BGP > Log Neighbor Changes | bgp log-neighbor-changes (1 on) | 0/1 flag | `0` | `0` = default; `1` = router bgp 65001 basics | router bgp 65001 basics |
| BGP > Redistribute-internal | bgp redistribute-internal (1 on) | 0/1 flag | `0` | `0` = default; `1` = bgp redistribute static / internal | bgp redistribute static / internal |
| BGP > Networks | List of network statement (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| BGP > Neighbors | List of neighbor (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| BGP > Timers > Keepalive | Keepalive on (1) / off (0) | number / code | `60` | `30` = bgp timers 30 90; `60` = default | bgp timers 30 90 |
| BGP > Timers > Holdtime | BGP holdtime, seconds | number / code | `180` | `90` = bgp timers 30 90; `180` = default | bgp timers 30 90 |
| BGP > Synchronization | BGP synchronization (1 on) | 0/1 flag | `1` | `0` = router bgp 65001 basics; `1` = default | router bgp 65001 basics |
| BGP > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| BGP > Networks > <network statement> | One entry per network statement; the value is the entry's text | text | (appears only when configured) | `10.1.1.0 255.255.255.0` | created by: router bgp 65001 basics |
| BGP > Neighbors > <neighbor> > NeighborAS | Neighbor remote-as | number / code | (appears only when configured) | `65002` = router bgp 65001 basics | created by: router bgp 65001 basics |
| BGP > Neighbors > <neighbor> > Next-Hop-Self | neighbor next-hop-self (1 on) | 0/1 flag | (appears only when configured) | `0` = router bgp 65001 basics; `1` = bgp neighbor next-hop-self / description | bgp neighbor next-hop-self / description |
| BGP > Redistribution > <redistributed source> | One entry per redistributed source; the value is the entry's text | text | (appears only when configured) | `Static` | created by: bgp redistribute static / internal |

## EIGRP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| EIGRP | List of EIGRP AS (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| EIGRP > <EIGRP AS> > Auto Summary | auto-summary (1 on) | 0/1 flag | (appears only when configured) | `0` = router eigrp 10 basics / eigrp no auto-summary; `1` = eigrp auto-summary | eigrp auto-summary; eigrp no auto-summary |
| EIGRP > <EIGRP AS> > Networks > <network statement> | One entry per network statement; the value is the entry's text | text | (appears only when configured) | `10.1.1.0 0.0.0.255` | created by: router eigrp 10 basics |
| EIGRP > <EIGRP AS> > Router ID | Router ID | IPv4 address | (appears only when configured) | `1.1.1.1` | created by: router eigrp 10 basics |
| EIGRP > <EIGRP AS> > Neighbors | List of neighbor (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: router eigrp 10 basics |
| EIGRP > <EIGRP AS> > Passive Interface > <interface> | One entry per interface; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = router eigrp 10 basics / interface tunnel 0 (GRE); `1` = eigrp passive-interface / eigrp passive-interface default | eigrp passive-interface; eigrp passive-interface default |
| EIGRP > <EIGRP AS> > Metrics | EIGRP metric weights (K values) | text | (appears only when configured) | `1 0 1 0 0` | created by: router eigrp 10 basics |
| EIGRP > <EIGRP AS> > Distances > <distance> | One entry per distance; the value is the entry's text | text | (appears only when configured) | `internal 80 external 170` | eigrp distance 80 170 |
| EIGRP > <EIGRP AS> > Variance | EIGRP variance | number / code | (appears only when configured) | `1` = router eigrp 10 basics; `2` = eigrp variance 2 | eigrp variance 2 |
| EIGRP > <EIGRP AS> > Redistribution > <redistributed source> | One entry per redistributed source; the value is the entry's text | text | (appears only when configured) | `Static` | created by: eigrp redistribute static |
| EIGRP > <EIGRP AS> > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: router eigrp 10 basics |

## ACL

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| ACL | List of access list (name or number) (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| ACL > <access list (name or number)> | One entry per access list (name or number); the value is the entry's text | text | (appears only when configured) | `permit any`, `permit ip any any ⏎ permit tcp any host 10.1.…`, `deny tcp any any eq telnet ⏎ deny tcp any any…` … | access-list 101 extended tcp eq 80 |

## ACLV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| ACLV6 | List of IPv6 access list (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| ACLV6 > <IPv6 access list> | One entry per IPv6 access list; the value is the entry's text | text | (appears only when configured) | `permit ipv6 any any`, `permit tcp any any eq www ⏎ deny ipv6 any any` | created by: ipv6 traffic-filter V6 in / out; ipv6 access-list V6-WEB |

## NAT

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NAT > Pools | List of pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NAT > Inside Source List | List of inside source list rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NAT > Outside Source List | List of outside source list rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NAT > Inside Source Static | List of static inside NAT entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NAT > Outside Source Static | List of static outside NAT entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NAT > Pools > <pool> | One entry per pool; the value is the entry's text | text | (appears only when configured) | `203.0.113.10-203.0.113.20` | created by: ip nat pool P (netmask) |
| NAT > Inside Source List > <inside source list rule> | One entry per inside source list rule; the value is the entry's text | text | (appears only when configured) | `P`, `P2`, `GigabitEthernet1/0/28` | created by: ip nat inside source list 1 pool P; ip nat inside source list 2 pool P2 overload |
| NAT > Outside Source List > <outside source list rule> | One entry per outside source list rule; the value is the entry's text | text | (appears only when configured) | `P` | created by: ip nat outside source list |
| NAT > Inside Source Static > <static inside NAT entry> | One entry per static inside NAT entry; the value is the entry's text | text | (appears only when configured) | `10.1.1.5 203.0.113.5 `, `tcp 10.1.1.6 80 203.0.113.6 8080 ` | created by: ip nat inside source static 10.1.1.5 203.0.113.5; ip nat inside source static tcp (port forward) |
| NAT > Outside Source Static > <static outside NAT entry> | One entry per static outside NAT entry; the value is the entry's text | text | (appears only when configured) | `203.0.113.9 10.1.1.9 ` | created by: ip nat outside source static |

## NATV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NATV6 > PREFIX > PREFIX IP | NAT64 prefix | IPv4 address | `0.0.0.0` |  |  |
| NATV6 > PREFIX > PREFIX MASK | NAT64 prefix mask | IPv4 address | `0.0.0.0` |  |  |
| NATV6 > Pools | List of pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NATV6 > Inside Source List | List of inside source list rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NATV6 > Inside Source Static | List of static inside NAT entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## DHCP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP > DHCP Enable | service dhcp (1 on) | 0/1 flag | `1` | `0` = no service dhcp; `1` = service dhcp / default | no service dhcp; service dhcp |
| DHCP > Pools | List of pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCP > Excluded Addresses | List of excluded range (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCP > Subscriber ID | ip dhcp subscriber-id | 0/1 flag | `0` |  |  |
| DHCP > DHCP Reservation | DHCP reservations | text / list (empty by default) | `(empty)` |  |  |
| DHCP > Pools > <pool> > IPs | Pool settings as one text block | text | (appears only when configured) | `LAN ⏎ 10.1.1.0 ⏎ 10.1.1.1 ⏎ 255.255.255.0 ⏎ 1…`, `HOST ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0 …` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > Name | Name | text | (appears only when configured) | `LAN`, `HOST` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > DNS Server | Pool DNS server | IPv4 address | (appears only when configured) | `8.8.8.8`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > Default Gateway | Pool default router | IPv4 address | (appears only when configured) | `10.1.1.1`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > Start IP address | Pool network/start address | IPv4 address | (appears only when configured) | `10.1.1.0`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > Subnet mask | Pool subnet mask | IPv4 address | (appears only when configured) | `255.255.255.0`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > Max Users | Addresses available in the pool | number / code | (appears only when configured) | `256` = ip dhcp pool LAN (all options); `512` = ip dhcp pool HOST reservation | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > TFTP Server | Pool option 150 TFTP server | IPv4 address | (appears only when configured) | `10.1.1.5`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > WLC Address | Pool option 43 WLC address | IPv4 address | (appears only when configured) | `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > Domain Name | Domain name | text | (appears only when configured) | `ccna.com`, `(empty)` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Excluded Addresses > <excluded range> | One entry per excluded range; the value is the entry's text | text | (appears only when configured) | `10.1.1.1 10.1.1.10` | created by: ip dhcp excluded-address |

## DHCP Server

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Server > DHCP Enable | service dhcp (1 on) | 0/1 flag | `1` | `0` = no service dhcp; `1` = service dhcp / default | no service dhcp; service dhcp |
| DHCP Server > Pools | List of pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCP Server > Excluded Addresses | List of excluded range (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCP Server > Subscriber ID | ip dhcp subscriber-id | 0/1 flag | `0` |  |  |
| DHCP Server > DHCP Reservation | DHCP reservations | text / list (empty by default) | `(empty)` |  |  |
| DHCP Server > Pools > <pool> > IPs | Pool settings as one text block | text | (appears only when configured) | `LAN ⏎ 10.1.1.0 ⏎ 10.1.1.1 ⏎ 255.255.255.0 ⏎ 1…`, `HOST ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0 …` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Name | Name | text | (appears only when configured) | `LAN`, `HOST` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > DNS Server | Pool DNS server | IPv4 address | (appears only when configured) | `8.8.8.8`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Default Gateway | Pool default router | IPv4 address | (appears only when configured) | `10.1.1.1`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Start IP address | Pool network/start address | IPv4 address | (appears only when configured) | `10.1.1.0`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Network Address | Pool network address | IPv4 address | (appears only when configured) | `10.1.1.0`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Subnet mask | Pool subnet mask | IPv4 address | (appears only when configured) | `255.255.255.0`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Max Users | Addresses available in the pool | number / code | (appears only when configured) | `256` = ip dhcp pool LAN (all options); `512` = ip dhcp pool HOST reservation | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > TFTP Server | Pool option 150 TFTP server | IPv4 address | (appears only when configured) | `10.1.1.5`, `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > WLC Address | Pool option 43 WLC address | IPv4 address | (appears only when configured) | `0.0.0.0` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > Domain Name | Domain name | text | (appears only when configured) | `ccna.com`, `(empty)` | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Excluded Addresses > <excluded range> | One entry per excluded range; the value is the entry's text | text | (appears only when configured) | `10.1.1.1 10.1.1.10` | created by: ip dhcp excluded-address |

## DHCP Relay Agent

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Relay Agent > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `1` | `0` = no service dhcp; `1` = service dhcp / default | no service dhcp; service dhcp |
| DHCP Relay Agent > Relay Information Trust All | ip dhcp relay information trust-all (1 on) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp relay information trust-all | ip dhcp relay information trust-all |

## VTP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| VTP > Domain Name | Domain name | text | `(empty)` | `CCNA` | vtp domain CCNA / password cisco |
| VTP > VTP Mode | VTP mode | number / code | `0` | `0` = server / vtp mode server; `1` = client / vtp mode client; `2` = transparent / vtp mode transparent | vtp mode client; vtp mode transparent; vtp mode server |
| VTP > VTP Password | VTP password | text | `(empty)` | `cisco` | vtp domain CCNA / password cisco |
| VTP > VTP Version | VTP version | number / code | `1` | `1` = default; `2` = vtp version 2 | vtp version 2 |

## OSPF

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| OSPF | List of OSPF process (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| OSPF > <OSPF process> > Router ID | Router ID | IPv4 address | (appears only when configured) | `1.1.1.1` | created by: router ospf 1 basics |
| OSPF > <OSPF process> > Area Authentication > <area> | One entry per area; the value is the entry's text | number / code | (appears only when configured) | `0` = router ospf 1 basics / ospf area 2 nssa; `1` = ospf area 0 authentication; `2` = ospf area 0 authentication message-digest | ospf area 0 authentication; ospf area 0 authentication message-digest |
| OSPF > <OSPF process> > Auto Cost | auto-cost reference-bandwidth, Mbps | number / code | (appears only when configured) | `100` = router ospf 1 basics; `1000` = ospf auto-cost reference-bandwidth 1000 | ospf auto-cost reference-bandwidth 1000 |
| OSPF > <OSPF process> > Distances > <distance> | One entry per distance; the value is the entry's text | text | (appears only when configured) | `intra-area 100 inter-area 100 external 100` | ospf distance 100 |
| OSPF > <OSPF process> > Area > <OSPF area> > Area Status | Area type (stub, stub no-summary, nssa) | text | (appears only when configured) | `(empty)`, `1 stub no-summary`, `2 nssa` | ospf area 1 stub; ospf area 1 stub no-summary |
| OSPF > <OSPF process> > Area > <OSPF area> > Virtual Link | Virtual link | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: router ospf 1 basics; ospf area 2 nssa |
| OSPF > <OSPF process> > Area > <OSPF area> > Area Default Cost | area default-cost | number / code | (appears only when configured) | `1` = ospf area 1 stub / ospf area 2 nssa; `20` = ospf area 1 default-cost 20 | ospf area 1 default-cost 20 |
| OSPF > <OSPF process> > Area Range > <area range> | One entry per area range; the value is the entry's text | text | (appears only when configured) | `1 10.2.0.0 255.255.0.0` | created by: ospf area 1 range |
| OSPF > <OSPF process> > Default Information | default-information originate (1 on) | 0/1 flag | (appears only when configured) | `0` = router ospf 1 basics; `1` = ospf default-information originate | ospf default-information originate |
| OSPF > <OSPF process> > Log Adjacengy Changes | log-adjacency-changes present | text | (appears only when configured) | `Log Adjacengy Changes` | created by: router ospf 1 basics |
| OSPF > <OSPF process> > Passive Interface > <interface> | One entry per interface; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = router ospf 1 basics / ospf no passive-interface; `1` = ospf passive-interface / ospf passive-interface default | ospf passive-interface; ospf passive-interface default; ospf no passive-interface |
| OSPF > <OSPF process> > Networks > <network statement> | One entry per network statement; the value is the entry's text | text | (appears only when configured) | `10.2.2.0 0.0.0.255 1`, `10.1.1.0 0.0.0.255 0` | created by: router ospf 1 basics |
| OSPF > <OSPF process> > Redistribution > <redistributed source> | One entry per redistributed source; the value is the entry's text | text | (appears only when configured) | `Static`, `Connected` | created by: ospf redistribute static subnets; ospf redistribute connected |
| OSPF > <OSPF process> > Area Range | List of area range (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: router ospf 1 basics |
| OSPF > <OSPF process> > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: router ospf 1 basics |

## RIPV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| RIPV6 | List of RIPng process (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| RIPV6 > <RIPng process> > RIPV6 Distance | RIPng distance | number / code | (appears only when configured) | `120` | created by: ipv6 rip RIPNG enable |
| RIPV6 > <RIPng process> > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 rip RIPNG enable |
| RIPV6 > <RIPng process> > RIPV6 ShutDown | RIPng process shutdown flag | 0/1 flag | (appears only when configured) | `1` | created by: ipv6 rip RIPNG enable |

## EIGRPV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| EIGRPV6 | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| EIGRPV6 > <EIGRPv6 AS> > Passive Interface > <interface> | One entry per interface; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE); `1` = ipv6 router eigrp 20 settings | ipv6 router eigrp 20 settings |
| EIGRPV6 > <EIGRPv6 AS> > Metrics | EIGRP metric weights (K values) | text | (appears only when configured) | `1 0 1 0 0` | created by: ipv6 eigrp 20 |
| EIGRPV6 > <EIGRPv6 AS> > Shutdown | Process shut down (1 yes) | 0/1 flag | (appears only when configured) | `0` = ipv6 router eigrp 20 settings | ipv6 router eigrp 20 settings |
| EIGRPV6 > <EIGRPv6 AS> > Router ID | Router ID | IPv4 address | (appears only when configured) | `1.1.1.1` | created by: ipv6 eigrp 20 |
| EIGRPV6 > <EIGRPv6 AS> > Neighbors | List of neighbor (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 eigrp 20 |
| EIGRPV6 > <EIGRPv6 AS> > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 eigrp 20 |

## OSPFV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| OSPFV6 | List of OSPFv3 process (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| OSPFV6 > <OSPFv3 process> > Router ID | Router ID | IPv4 address | (appears only when configured) | `1.1.1.1` | created by: ipv6 ospf 1 area 0 |
| OSPFV6 > <OSPFv3 process> > Auto Cost | auto-cost reference-bandwidth, Mbps | number / code | (appears only when configured) | `1000` = ipv6 router ospf 1 settings | ipv6 router ospf 1 settings |
| OSPFV6 > <OSPFv3 process> > Areav6 > <OSPFv3 area> > Areav6 | List of OSPFv3 area (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 ospf 1 area 0 |
| OSPFV6 > <OSPFv3 process> > Areav6 > <OSPFv3 area> > Virtual Link | Virtual link | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 ospf 1 area 0 |
| OSPFV6 > <OSPFv3 process> > Log Adjacency Changes | log-adjacency-changes (1 on) | 0/1 flag | (appears only when configured) | `1` | created by: ipv6 ospf 1 area 0 |
| OSPFV6 > <OSPFv3 process> > Passive Interface Default > <interface> | One entry per interface; the value is the entry's text | text | (appears only when configured) | `1` = ipv6 router ospf 1 settings | ipv6 router ospf 1 settings |
| OSPFV6 > <OSPFv3 process> > Shutdown | Process shut down (1 yes) | 0/1 flag | (appears only when configured) | `1` | created by: ipv6 ospf 1 area 0 |
| OSPFV6 > <OSPFv3 process> > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 ospf 1 area 0 |
| OSPFV6 > <OSPFv3 process> > Default Information | default-information originate (1 on) | 0/1 flag | (appears only when configured) | `1` = ipv6 router ospf 1 settings | ipv6 router ospf 1 settings |
| OSPFV6 > <OSPFv3 process> > Area Range | List of area range (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 ospf 1 area 0 |

## NDV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NDV6 > Neighbors | List of neighbor (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NDV6 > General Prefixes | List of IPv6 general prefix (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NDV6 > General Prefixes > <IPv6 general prefix> | One entry per IPv6 general prefix; the value is the entry's text | text | (appears only when configured) | `GP-2001:DB8:100::-48` | created by: ipv6 general-prefix GP 2001:db8:100::/48 |

## DHCPv6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCPv6 > DHCPv6 Pools | List of DHCPv6 pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCPv6 > Local Pools | List of IPv6 local pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Pool Name | Pool name | text | (appears only when configured) | `POOL6` | created by: ipv6 dhcp server POOL6 |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > DNS | DHCPv6 DNS server | text | (appears only when configured) | `2001:DB8::53` | created by: ipv6 dhcp server POOL6 |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Domain Name | Domain name | text | (appears only when configured) | `ccna.com` | created by: ipv6 dhcp server POOL6 |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegation Pool | prefix delegation pool | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 dhcp server POOL6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Local Pool Name | Local pool name | text | (appears only when configured) | `LP6` | created by: ipv6 local pool LP6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Prefix | IPv6 prefix length / prefix | text | (appears only when configured) | `2001:DB8:200::` | created by: ipv6 local pool LP6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Prefix Length | Prefix length | number / code | (appears only when configured) | `48` = ipv6 local pool LP6 | created by: ipv6 local pool LP6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Sub Prefix Length | Sub-prefix length | number / code | (appears only when configured) | `64` = ipv6 local pool LP6 | created by: ipv6 local pool LP6 |

## SNMP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| SNMP > SNMP Communities | List of SNMP community (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| SNMP > Trap Receivers | SNMP trap receivers | text / list (empty by default) | `(empty)` |  |  |
| SNMP > SNMP Communities > <SNMP community> | One entry per SNMP community; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = snmp-server community public ro; `1` = snmp-server community private rw | created by: snmp-server community public ro; snmp-server community private rw |

## TCP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| TCP > Service Nagle | service nagle (1 on) | 0/1 flag | `0` | `0` = default; `1` = service nagle | service nagle |
| TCP > TCP MSS | ip tcp mss | 0/1 flag | `0` |  |  |

## Firewall

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Firewall > IP Inspect Names | List of CBAC inspect rule set (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Firewall > Global Alert | CBAC alerts (1 on, 0 = ip inspect alert-off) | 0/1 flag | `1` |  |  |
| Firewall > Global Audit Trail | ip inspect audit-trail (-1 default/off, 1 on) | number / code | `-1` |  |  |
| Firewall > DNS Timeout | ip inspect dns-timeout, ms | number / code | `5000` |  |  |
| Firewall > FIN-WAIT Time | ip inspect tcp finwait-time, ms | number / code | `5000` |  |  |
| Firewall > SYN-WAIT Time | ip inspect tcp synwait-time, ms | number / code | `30000` |  |  |
| Firewall > UDP Idle Time | ip inspect udp idle-time, ms | number / code | `30000` |  |  |
| Firewall > TCP Idle Time | ip inspect tcp idle-time, ms | number / code | `3600000` |  |  |
| Firewall > MAX Incomplete High | ip inspect max-incomplete high | number / code | `4294967295` |  |  |
| Firewall > MAX Incomplete Low | ip inspect max-incomplete low | number / code | `4294967295` |  |  |
| Firewall > TCP MAX Incomplete Host | ip inspect tcp max-incomplete host | number / code | `4294967295` |  |  |
| Firewall > TCP MAX Incomplete Host Blocktime | block-time, minutes | 0/1 flag | `0` |  |  |
| Firewall > One Minute High | ip inspect one-minute high | number / code | `4294967295` |  |  |
| Firewall > One Minute Low | ip inspect one-minute low | number / code | `4294967295` |  |  |

## IPS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| IPS > Ips List | List of IPS rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IPS > Signature Categories | List of IPS signature category (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IPS > Signature | IPS signature settings | text / list (empty by default) | `(empty)` |  |  |
| IPS > Notify Log | ip ips notify log (1 on) | 0/1 flag | `1` |  |  |
| IPS > Config Location | ip ips config location | text / list (empty by default) | `(empty)` |  |  |
| IPS > Config Location Retries | config location retries | 0/1 flag | `1` |  |  |

## Parser View

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Parser View > Views | List of parser view (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## Command Privilege

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Command Privilege > Commands | List of privilege command (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Command Privilege > Commands > <privilege command> | One entry per privilege command; the value is the entry's text | text | (appears only when configured) | `privilege exec level 5 show running-config` | created by: privilege exec level 5 show running-config |

## Custom Queues

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List | List of queue protocol rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Custom Queues > Custom Queue Info List > <custom queue list> > Queues Infos > <queue> | One entry per queue; the value is the entry's text | text | `(empty)` | `(empty)`, `queue-list 1 queue 1 byte-count 3000` | queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Default Queue | queue-list default queue | text | `(empty)` | `queue-list 1 default 2`, `(empty)` | queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > IP | Rule matches IP (1) | 0/1 flag | (appears only when configured) | `1` = queue-list 1 | created by: queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > IPv6 | Rule matches IPv6 (1) | 0/1 flag | (appears only when configured) | `0` = queue-list 1 | created by: queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > Keyword | Keyword code | number / code | (appears only when configured) | `0` = list (ACL); `1` = tcp port / queue-list 1; `2` = udp port | (see codes) |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > Key Value | Port value | number / code | (appears only when configured) | `80` = queue-list 1 | created by: queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > Queue Index | Queue number | 0/1 flag | (appears only when configured) | `1` = queue-list 1 | created by: queue-list 1 |

## Class Maps

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Class Maps > Class Map List > <class map> > Map Type | Class map type | number / code | `0` | `0` = QoS class map (match-all or match-any) / class-map match-all C-ALL; `2` = inspect class map (zone firewall) / zone security IN / OUT + zone-pair | (see codes) |
| Class Maps > Class Map List > <class map> > Statements > <match statement> | One entry per match statement; the value is the entry's text | text | `any` | `any`, `protocol tcp`, `protocol udp` … | created by: zone security IN / OUT + zone-pair; class-map match-all C-ALL |
| Class Maps > Class Map List > <class map> > Statements | List of match statement (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: class-map match-any C-ANY (dscp) |

## Policy Maps

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Policy Maps > Policy Map List | List of policy map (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Policy Maps > Policy Map List > <policy map> > Policy Map Name | Policy map name | text | (appears only when configured) | `IN-TO-OUT`, `QOS` | created by: zone security IN / OUT + zone-pair; policy-map QOS (priority / bandwidth / police) |
| Policy Maps > Policy Map List > <policy map> > Policy Map Type | Policy map type | number / code | (appears only when configured) | `0` = QoS policy map / policy-map QOS (priority / bandwidth / police); `2` = inspect policy map (zone firewall) / zone security IN / OUT + zone-pair | (see codes) |
| Policy Maps > Policy Map List > <policy map> > <class> > Class Map | Class used in the policy | text | (appears only when configured) | `IN-PROTOCOLS` | created by: zone security IN / OUT + zone-pair |
| Policy Maps > Policy Map List > <policy map> > <class> > Action | Action for the class | number / code | (appears only when configured) | `0` = drop log / no action set; `1` = drop; `2` = inspect / zone security IN / OUT + zone-pair; `3` = pass | (see codes) |
| Policy Maps > Policy Map List > <policy map> > <class> > Map Name | Class name | text | (appears only when configured) | `C-ANY`, `C-ALL`, `class-default` | created by: policy-map QOS (priority / bandwidth / police) |
| Policy Maps > Policy Map List > <policy map> > <class> > Bandwidth | bandwidth (kbps) for the class | number / code | (appears only when configured) | `0` = policy-map QOS (priority / bandwidth / police); `200` = policy-map QOS (priority / bandwidth / police) | created by: policy-map QOS (priority / bandwidth / police) |
| Policy Maps > Policy Map List > <policy map> > <class> > Queue Limit | queue-limit | number / code | (appears only when configured) | `64` = policy-map QOS (priority / bandwidth / police) | created by: policy-map QOS (priority / bandwidth / police) |
| Policy Maps > Policy Map List > <policy map> > <class> > Priority | priority (kbps) / HSRP priority | number / code | (appears only when configured) | `0` = policy-map QOS (priority / bandwidth / police); `100` = policy-map QOS (priority / bandwidth / police) | created by: policy-map QOS (priority / bandwidth / police) |

## Parameter Maps

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Parameter Maps > Parameter Map List | List of parameter map (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Parameter Maps > Parameter Map List > <parameter map> > Parameter Map Name | Parameter map name | text | (appears only when configured) | `PM` | created by: parameter-map type inspect PM |
| Parameter Maps > Parameter Map List > <parameter map> > Parameter Map Type | Parameter map type | number / code | (appears only when configured) | `2` = inspect / parameter-map type inspect PM | (see codes) |
| Parameter Maps > Parameter Map List > <parameter map> > Alert | Alert setting (-1 default, 1 on, 0 off) | number / code | (appears only when configured) | `0` = alert off; `1` = alert on / parameter-map type inspect PM; `-1` = not set (default) | (see codes) |
| Parameter Maps > Parameter Map List > <parameter map> > Audit-Trail | audit-trail (1 on) | 0/1 flag | (appears only when configured) | `1` = parameter-map type inspect PM | created by: parameter-map type inspect PM |

## Priority Queue

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Priority Queue > Priority Lists | List of priority list (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Priority Queue > Priority Lists > <priority list> > Protocol | priority-list protocol rule | text | (appears only when configured) | ` protocol ip high tcp 23` | created by: priority-list 1 |
| Priority Queue > Priority Lists > <priority list> > Default | priority-list default queue | text | (appears only when configured) | `low` | created by: priority-list 1 |

## IKE

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| IKE > Crypto ISAKMP Policy > 10001 > Number | Policy / sequence number | number / code | `10001` |  |  |
| IKE > Crypto ISAKMP Policy > 10001 > Authentication type | ISAKMP authentication | text | `RSA Signature` |  |  |
| IKE > Crypto ISAKMP Policy > 10001 > Hash algorithm | ISAKMP hash | text | `SHA` |  |  |
| IKE > Crypto ISAKMP Policy > 10001 > Encryption | ISAKMP encryption | text | `des` |  |  |
| IKE > Crypto ISAKMP Policy > 10001 > Group | Diffie-Hellman group | 0/1 flag | `1` |  |  |
| IKE > Crypto ISAKMP Policy > 10001 > Lifetime | SA lifetime, seconds | number / code | `86400` |  |  |
| IKE > Crypto ISAKMP Key Address Pairs | List of ISAKMP pre-shared key (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IKE > Crypto ISAKMP Key Address Pairs IPv6 | List of ISAKMP IPv6 pre-shared key (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IKE > Crypto Transform Sets | List of IPsec transform set (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IKE > Crypto Map Sets | List of crypto map (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IKE > Crypto Map Sets IPv6 | IPv6 crypto maps | text / list (empty by default) | `(empty)` |  |  |
| IKE > Crypto Dynamic Maps | List of dynamic crypto map (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IKE > Security Association | crypto ipsec security-association lifetime, seconds | number / code | `3600` | `1800` = crypto ipsec security-association lifetime seconds 1800; `3600` = default | crypto ipsec security-association lifetime seconds 1800 |
| IKE > ISAKMP Enable | crypto isakmp enable (1 on) | 0/1 flag | `1` | `0` = no crypto isakmp enable (if supported); `1` = default | no crypto isakmp enable (if supported) |
| IKE > Crypto ISAKMP Policy > 10 > Number | Policy / sequence number | number / code | (appears only when configured) | `10` = crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) | created by: crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) |
| IKE > Crypto ISAKMP Policy > 10 > Authentication type | ISAKMP authentication | text | (appears only when configured) | `PreShare Key` | created by: crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) |
| IKE > Crypto ISAKMP Policy > 10 > Hash algorithm | ISAKMP hash | text | (appears only when configured) | `SHA` | isakmp hash md5; isakmp hash sha |
| IKE > Crypto ISAKMP Policy > 10 > Encryption | ISAKMP encryption | text | (appears only when configured) | `aes 256` | isakmp encryption des; isakmp encryption 3des; isakmp encryption aes |
| IKE > Crypto ISAKMP Policy > 10 > Group | Diffie-Hellman group | number / code | (appears only when configured) | `1` = isakmp group 1; `2` = isakmp group 2; `5` = crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) / isakmp group 5 | isakmp group 1; isakmp group 2; isakmp group 5 |
| IKE > Crypto ISAKMP Policy > 10 > Lifetime | SA lifetime, seconds | number / code | (appears only when configured) | `3600` = crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) | created by: crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) |
| IKE > Crypto ISAKMP Key Address Pairs > <ISAKMP pre-shared key> | One entry per ISAKMP pre-shared key; the value is the entry's text | IPv4 address | (appears only when configured) | `203.0.113.2` | created by: crypto isakmp key + address |
| IKE > Crypto Transform Sets > <IPsec transform set> > Name | Name | text | (appears only when configured) | `TS`, `TS2` | created by: crypto ipsec transform-set TS esp-aes esp-sha-hmac; crypto ipsec transform-set TS2 esp-3des esp-md5-hmac |
| IKE > Crypto Transform Sets > <IPsec transform set> > AH Transform | AH transform code | number / code | (appears only when configured) | `0` = none / crypto ipsec transform-set TS esp-aes esp-sha-hmac; `1` = ah-md5-hmac; `2` = ah-sha-hmac | (see codes) |
| IKE > Crypto Transform Sets > <IPsec transform set> > ESP Authentication Transform | ESP authentication transform | number / code | (appears only when configured) | `0` = none; `1` = esp-md5-hmac / crypto ipsec transform-set TS2 esp-3des esp-md5-hmac; `2` = esp-sha-hmac / crypto ipsec transform-set TS esp-aes esp-sha-hmac | (see codes) |
| IKE > Crypto Transform Sets > <IPsec transform set> > ESP Encryption Transform | ESP encryption transform | number / code | (appears only when configured) | `0` = none; `1` = esp-aes when no esp auth transform follows; `2` = esp-aes 192; `3` = esp-aes 256; `4` = esp-aes (with esp-sha/md5-hmac) / crypto ipsec transform-set TS esp-aes esp-sha-hmac; `5` = esp-des; `6` = esp-3des / crypto ipsec transform-set TS2 esp-3des esp-md5-hmac | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Name | Name | text | (appears only when configured) | `CMAP` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Respond | crypto map respond flag | 0/1 flag | (appears only when configured) | `0` = crypto map CMAP 10 ipsec-isakmp | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Number | Policy / sequence number | number / code | (appears only when configured) | `10` = crypto map CMAP 10 ipsec-isakmp | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Peers > <crypto peer> > Address | Address | IPv4 address | (appears only when configured) | `203.0.113.2` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > Name | Name | text | (appears only when configured) | `TS` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > AH Transform | AH transform code | number / code | (appears only when configured) | `0` = none / crypto map CMAP 10 ipsec-isakmp; `1` = ah-md5-hmac; `2` = ah-sha-hmac | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > ESP Authentication Transform | ESP authentication transform | number / code | (appears only when configured) | `0` = none; `1` = esp-md5-hmac; `2` = esp-sha-hmac / crypto map CMAP 10 ipsec-isakmp | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > ESP Encryption Transform | ESP encryption transform | number / code | (appears only when configured) | `0` = none; `1` = esp-aes when no esp auth transform follows; `2` = esp-aes 192; `3` = esp-aes 256; `4` = esp-aes (with esp-sha/md5-hmac) / crypto map CMAP 10 ipsec-isakmp; `5` = esp-des; `6` = esp-3des | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Match address | ACL matched by the crypto map | number / code | (appears only when configured) | `110` = crypto map CMAP 10 ipsec-isakmp | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Ports | Interfaces this applies to | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Name | Name | text | (appears only when configured) | `DMAP` | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Sequence number | Sequence number | number / code | (appears only when configured) | `10` = crypto dynamic-map DMAP 10 | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > Name | Name | text | (appears only when configured) | `TS` | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > AH Transform | AH transform code | number / code | (appears only when configured) | `0` = none / crypto dynamic-map DMAP 10; `1` = ah-md5-hmac; `2` = ah-sha-hmac | (see codes) |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > ESP Authentication Transform | ESP authentication transform | number / code | (appears only when configured) | `0` = none; `1` = esp-md5-hmac; `2` = esp-sha-hmac / crypto dynamic-map DMAP 10 | (see codes) |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > ESP Encryption Transform | ESP encryption transform | number / code | (appears only when configured) | `0` = none; `1` = esp-aes when no esp auth transform follows; `2` = esp-aes 192; `3` = esp-aes 256; `4` = esp-aes (with esp-sha/md5-hmac) / crypto dynamic-map DMAP 10; `5` = esp-des; `6` = esp-3des | (see codes) |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Reverse-route | reverse-route (1 on) | 0/1 flag | (appears only when configured) | `0` = crypto dynamic-map DMAP 10 | created by: crypto dynamic-map DMAP 10 |

## GRE

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| GRE > Interface Tunnels | List of tunnel interface (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| GRE > Interface Tunnels > <tunnel interface> > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Port Type | Port media code: 5 or 6 = fiber (see the reference's Port Type codes) | number / code | (appears only when configured) | `2` = copper Ethernet (10 Mb); `3` = copper FastEthernet; `4` = copper GigabitEthernet; `5` = FIBER FastEthernet; `6` = FIBER GigabitEthernet; `7` = serial; `16` = port-channel (EtherChannel); `17` = VLAN interface; `25` = tunnel / interface tunnel 0 (GRE); `29` = Virtual-Access | (see codes) |
| GRE > Interface Tunnels > <tunnel interface> > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | number / code | (appears only when configured) | `14400000` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Description | Interface description | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Link to  | Device/port this port is cabled to | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Tx Ring Limit | tx-ring-limit value | number / code | (appears only when configured) | `10` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > LLDP Transmit | LLDP transmit on this port (1 on, 0 = no lldp transmit) | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > LLDP Receive | LLDP receive on this port (1 on, 0 = no lldp receive) | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Port Up | Line protocol up (1) or down (0) | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IP Address | IPv4 / IPv6 address | IPv4 address | (appears only when configured) | `172.16.0.1` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Subnet Mask | IPv4 subnet mask | IPv4 address | (appears only when configured) | `255.255.255.252` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IPv6 Enable | ipv6 enable on the interface (1 yes) | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Auto Config | ipv6 address autoconfig (1 yes) | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Link Local | IPv6 link-local address | IPv4 address | (appears only when configured) | `0.0.0.0` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Ipv6 Addresses | List of IPv6 address (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Ipv6 Address | List of IPv6 address (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > mtu | Interface MTU (mtu) | number / code | (appears only when configured) | `1476` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > ip mtu | IP MTU (ip mtu) | number / code | (appears only when configured) | `1500` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > ipv6 mtu | IPv6 MTU (ipv6 mtu), 0 = not set | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > PPP Authentication | Legacy PPP authentication field (stays 2; use PPP > Authentication) | number / code | (appears only when configured) | `2` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > DHCP client enable | Interface gets its address by DHCP (ip address dhcp) | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IP Unnumberred Port | Interface borrowed by ip unnumbered | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IPv6 Unnumberred Port | Interface borrowed by ipv6 unnumbered | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > ND Suppressed RA | ipv6 nd ra suppress (1 = RAs suppressed) | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > ND IPv6 DNS Addresses | List of RA DNS server (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > CDP Enabled | CDP on (1) / off (0) (cdp enable / cdp run) | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > NAT | NAT role of the interface | number / code | (appears only when configured) | `0` = none / interface tunnel 0 (GRE); `1` = ip nat inside; `2` = ip nat outside | (see codes) |
| GRE > Interface Tunnels > <tunnel interface> > IPv6 NAT | ipv6 nat on the interface (NAT64) | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IKEv1 Enable | IKEv1 enabled on the interface | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IPv6 NAT Prefix | NAT64 prefix on the interface | text | (appears only when configured) | `0.0.0.0/0-` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Hot Standby | List of HSRP group (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Bandwidth Info | Bandwidth used by routing metrics, kbps (bandwidth / speed) | number / code | (appears only when configured) | `100` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Delay | Interface delay, tens of microseconds (delay) | number / code | (appears only when configured) | `50000` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > EIGRP Hello Interval | List of EIGRP AS (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > EIGRPV6 Hello Interval | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > RIP Split Horizon | RIP split horizon on (1) / off (0) | 0/1 flag | (appears only when configured) | `1` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Eigrpv6 Summary Address | List of EIGRPv6 summary (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > EIGRP Summary Addresses | List of EIGRP summary (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Helper Address | List of helper address (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Ip Inspect In | CBAC rule applied inbound (ip inspect X in) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Ip Inspect Out | CBAC rule applied outbound | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Port Autthentication | OSPF authentication type on the interface (ip ospf authentication ...) | number / code | (appears only when configured) | `0` = null; `1` = plain text; `2` = message-digest; `3` = key-chain; `4` = none configured (default) / interface tunnel 0 (GRE) | (see codes) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Authentication Key | OSPF plain-text key (ip ospf authentication-key) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Authentication Key Type | Encryption type of the OSPF key (0 clear, 7 = service password-encryption) | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Authentication Key Chain | Key chain used for OSPF authentication | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Cost | OSPF cost (ip ospf cost, or computed) | number / code | (appears only when configured) | `1000` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Dead Interval | OSPF dead interval, seconds | number / code | (appears only when configured) | `40` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Hello Interval | OSPF hello interval, seconds | number / code | (appears only when configured) | `10` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Message Digest Key | List of key ID (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > RIPv6 | List of RIPng process (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Eigrpv6 | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPFv3 | OSPFv3 settings on the interface (ipv6 ospf X area Y) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > OSPF Priority | OSPF DR priority | 0/1 flag | (appears only when configured) | `0` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Ospf Network Type | OSPF network type | number / code | (appears only when configured) | `0` = point-to-point; `5` = default (broadcast on Ethernet) / interface tunnel 0 (GRE) | (see codes) |
| GRE > Interface Tunnels > <tunnel interface> > Ips In | IPS rule applied inbound | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Ips Out | IPS rule applied outbound | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Zone Member | Security zone of the interface (zone-member security X) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Crypto Map | Crypto map applied to the interface | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Default IP Address Pool | peer default ip address pool | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Default IPv6 Address Pool | peer default ipv6 pool | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > IP Eigrp Authentication | EIGRP authentication on the interface | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Port number | Tunnel port number | number / code | (appears only when configured) | `35` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Source | Tunnel source interface/address | text | (appears only when configured) | `GigabitEthernet1/0/28` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Destination | Tunnel destination / exporter destination | IPv4 address | (appears only when configured) | `203.0.113.2` | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Mode | Tunnel mode (gre ip, ...) | text | (appears only when configured) | `gre ip` | created by: interface tunnel 0 (GRE) |

## Easy VPN Server

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Easy VPN Server > IP Local Pools | List of local address pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Easy VPN Server > Client Configuration Groups | List of Easy VPN group (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Easy VPN Server > IP Local Pools > <local address pool> > Name | Name | text | (appears only when configured) | `VPNPOOL` | created by: ip local pool VPNPOOL |
| Easy VPN Server > IP Local Pools > <local address pool> > Start IP | Pool start address | IPv4 address | (appears only when configured) | `192.168.100.1` | created by: ip local pool VPNPOOL |
| Easy VPN Server > IP Local Pools > <local address pool> > End IP | Pool end address | IPv4 address | (appears only when configured) | `192.168.100.50` | created by: ip local pool VPNPOOL |
| Easy VPN Server > Client Configuration Groups > <Easy VPN group> > Name | Name | text | (appears only when configured) | `VPNGRP` | created by: crypto isakmp client configuration group |
| Easy VPN Server > Client Configuration Groups > <Easy VPN group> > Key | Key / key ID | text | (appears only when configured) | `grpkey` | created by: crypto isakmp client configuration group |
| Easy VPN Server > Client Configuration Groups > <Easy VPN group> > Pool name | Address pool | text | (appears only when configured) | `VPNPOOL` | created by: crypto isakmp client configuration group |
| Easy VPN Server > Client Configuration Groups > <Easy VPN group> > Netmask | Netmask pushed to clients | IPv4 address | (appears only when configured) | `0.0.0.0` | created by: crypto isakmp client configuration group |

## Netflow

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Netflow > NFRECORDMGR | List of flow record (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Netflow > NFEXPORTERMGR | List of flow exporter (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Netflow > NFMONITORMGR | List of flow monitor (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Netflow > NFRECORDMGR > <flow record> > match ipv4 source address | flow record matches source address | 0/1 flag | (appears only when configured) | `0` = flow record / exporter / monitor | created by: flow record / exporter / monitor |
| Netflow > NFRECORDMGR > <flow record> > collect counter bytes | flow record collects byte counters | number / code | (appears only when configured) | `3` = flow record / exporter / monitor | created by: flow record / exporter / monitor |
| Netflow > NFEXPORTERMGR > <flow exporter> > Destination Address | Exporter destination | IPv4 address | (appears only when configured) | `10.9.9.9` | created by: flow record / exporter / monitor |
| Netflow > NFEXPORTERMGR > <flow exporter> > UDP Destination Port | Exporter UDP port | number / code | (appears only when configured) | `2055` = flow record / exporter / monitor | created by: flow record / exporter / monitor |
| Netflow > NFEXPORTERMGR > <flow exporter> > Version | RIP version (0 = not set: sends v1, receives v1/v2) | number / code | (appears only when configured) | `9` = flow record / exporter / monitor | created by: flow record / exporter / monitor |
| Netflow > NFMONITORMGR > <flow monitor> > Exporters > NFE | Exporter used by the flow monitor | text | (appears only when configured) | `NFE` | created by: flow record / exporter / monitor |
| Netflow > NFMONITORMGR > <flow monitor> > Record | Flow monitor record | text | (appears only when configured) | `NFR` | created by: flow record / exporter / monitor |

## Call Manager Express

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Call Manager Express > Dial Peers | List of dial peer (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Call Manager Express > EPhones | List of IP phone (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Call Manager Express > EPhone Directories | List of directory entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## Hsrp

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Hsrp | HSRP global settings | text / list (empty by default) | `(empty)` |  |  |
| Hsrp > 1 > Priority  | HSRP priority | number / code | (appears only when configured) | `110` = standby 1 priority 110 / preempt (side effect) | standby 1 priority 110 / preempt |
| Hsrp > 1 > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off; `1` = standby N preempt / standby 1 priority 110 / preempt (side effect) | (see codes) |

## Hsrpv6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Hsrpv6 | HSRPv6 global settings | text / list (empty by default) | `(empty)` |  |  |
| Hsrpv6 > 2 > Priority  | HSRP priority | number / code | (appears only when configured) | `100` | created by: standby 2 ipv6 autoconfig |
| Hsrpv6 > 2 > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off; `1` = standby N preempt | (see codes) |

## TTY

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| TTY | TTY line settings | text / list (empty by default) | `(empty)` |  |  |

## VLANS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| VLANS > <VLAN> > VLAN Name | VLAN name | text | `default`, `fddi-default`, `token-ring-default` … | `default`, `SALES`, `VOICE` … | created by: vlan 10 name SALES; vlan 20 / 99 |

## STP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| STP > VLAN | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| STP > RSTP | Spanning-tree mode | 0/1 flag | `0` | `0` = pvst / spanning-tree mode pvst; `1` = rapid-pvst (C9200L default); mst is rejected / spanning-tree mode rapid-pvst | spanning-tree mode rapid-pvst; spanning-tree mode pvst |
| STP > PortFast Default | spanning-tree portfast default (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree portfast default | spanning-tree portfast default |
| STP > BPDU Guard Default | spanning-tree portfast bpduguard default (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree portfast bpduguard default | spanning-tree portfast bpduguard default |
| STP > Loopguard Default | spanning-tree loopguard default (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree loopguard default | spanning-tree loopguard default |
| STP > Port Costs > <port> | One entry per port; the value is the entry's text | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| STP > VLAN > <VLAN> > VLAN Number | VLAN the STP setting applies to | number / code | (appears only when configured) | `1` = spanning-tree vlan 1 priority 4096; `10` = spanning-tree vlan 10 root primary; `20` = spanning-tree vlan 20 root secondary | created by: spanning-tree vlan 1 priority 4096; spanning-tree vlan 10 root primary |
| STP > VLAN > <VLAN> > Priority | priority (kbps) / HSRP priority | number / code | (appears only when configured) | `4096` = spanning-tree vlan 1 priority 4096; `24576` = spanning-tree vlan 10 root primary; `28672` = spanning-tree vlan 20 root secondary | created by: spanning-tree vlan 1 priority 4096; spanning-tree vlan 10 root primary |
| STP > Port Costs > <port> > Port Cost Values | spanning-tree cost commands on the port (text) | text | (appears only when configured) | ` spanning-tree cost 25` | spanning-tree vlan 1 cost 25 |

## PTP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| PTP > Mode | Tunnel mode (gre ip, ...) | text | `e2etransparent` |  |  |
| PTP > Priority1 | (meaning inferred from the item name) | number / code | `128` |  |  |
| PTP > Priority2 | (meaning inferred from the item name) | number / code | `128` |  |  |
| PTP > Port Data > Vlan1 | (meaning inferred from the item name) | text / list (empty by default) | `(empty)` |  |  |
| PTP > Port Data > GigabitEthernet1/0/1 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/1 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/1 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/1 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/1 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/1 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/2 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/2 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/2 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/2 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/2 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/2 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/3 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/3 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/3 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/3 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/3 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/3 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/4 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/4 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/4 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/4 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/4 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/4 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/5 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/5 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/5 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/5 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/5 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/5 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/6 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/6 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/6 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/6 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/6 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/6 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/7 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/7 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/7 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/7 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/7 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/7 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/8 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/8 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/8 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/8 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/8 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/8 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/9 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/9 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/9 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/9 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/9 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/9 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/10 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/10 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/10 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/10 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/10 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/10 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/11 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/11 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/11 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/11 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/11 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/11 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/12 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/12 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/12 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/12 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/12 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/12 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/13 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/13 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/13 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/13 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/13 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/13 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/14 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/14 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/14 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/14 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/14 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/14 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/15 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/15 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/15 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/15 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/15 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/15 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/16 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/16 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/16 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/16 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/16 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/16 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/17 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/17 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/17 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/17 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/17 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/17 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/18 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/18 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/18 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/18 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/18 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/18 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/19 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/19 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/19 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/19 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/19 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/19 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/20 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/20 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/20 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/20 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/20 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/20 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/21 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/21 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/21 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/21 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/21 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/21 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/22 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/22 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/22 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/22 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/22 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/22 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/23 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/23 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/23 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/23 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/23 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/23 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/24 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/24 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/24 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/24 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/24 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/24 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/25 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/25 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/25 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/25 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/25 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/25 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/26 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/26 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/26 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/26 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/26 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/26 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/27 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/27 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/27 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/27 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/27 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/27 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > GigabitEthernet1/0/28 > State | (meaning inferred from the item name) | text | `FAULTY` |  |  |
| PTP > Port Data > GigabitEthernet1/0/28 > Announce Interval | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| PTP > Port Data > GigabitEthernet1/0/28 > Announce Timeout | (meaning inferred from the item name) | number / code | `3` |  |  |
| PTP > Port Data > GigabitEthernet1/0/28 > Delay Request Interval | (meaning inferred from the item name) | number / code | `5` |  |  |
| PTP > Port Data > GigabitEthernet1/0/28 > Sync Interval | (meaning inferred from the item name) | 0/1 flag | `0` |  |  |
| PTP > Port Data > GigabitEthernet1/0/28 > Sync Fault Limit | (meaning inferred from the item name) | number / code | `500000000` |  |  |
| PTP > Port Data > Port-channel1 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: channel-group 1 mode active |
| PTP > Port Data > Port-channel2 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: channel-group 2 mode passive |
| PTP > Port Data > Port-channel3 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: channel-group 3 mode desirable |
| PTP > Port Data > Port-channel4 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: channel-group 4 mode auto |
| PTP > Port Data > Port-channel5 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: channel-group 5 mode on |
| PTP > Port Data > Vlan10 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface vlan 10 SVI |
| PTP > Port Data > Tunnel0 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: interface tunnel 0 (GRE) |
| PTP > Port Data > Virtual-Access1 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |

## REP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| REP > Admin VLAN | (meaning inferred from the item name) | 0/1 flag | `1` |  |  |
| REP > REP Segments | (meaning inferred from the item name) | text / list (empty by default) | `(empty)` |  |  |

## Key Chains

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Key Chains | List of key chain (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Key Chains > <key chain> > Key Name > Key ID > Key-String | Key string | text | (appears only when configured) | `secret` | key chain KC2 key 1 |
| Key Chains > <key chain> > Key Name > Key ID > Cryptographic Algorithm | Key chain algorithm | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ip ospf authentication key-chain KC |

## MLS QoS Enabled

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| MLS QoS Enabled | mls qos (1 on) | 0/1 flag | `0` | `0` = default; `1` = mls qos | mls qos |

## DHCP Snooping Binding DB Agent

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Snooping Binding DB Agent > Flash | DHCP snooping database URL | text | `(empty)` | `snoop.db` | ip dhcp snooping database flash:snoop.db / write-delay |
| DHCP Snooping Binding DB Agent > Write Delay | DHCP snooping database write-delay, seconds | number / code | `300` | `60` = ip dhcp snooping database flash:snoop.db / write-delay; `300` = default | ip dhcp snooping database flash:snoop.db / write-delay |

## EtherChannel

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| EtherChannel > Load Balance Method | port-channel load-balance method | number / code | `6` | `1` = dst-ip / port-channel load-balance dst-ip; `2` = dst-mac / port-channel load-balance dst-mac; `3` = src-dst-ip / port-channel load-balance src-dst-ip; `4` = src-dst-mac / port-channel load-balance src-dst-mac; `5` = src-ip / port-channel load-balance src-ip; `6` = default (src-mac) / port-channel load-balance src-mac | port-channel load-balance dst-mac; port-channel load-balance src-dst-mac; port-channel load-balance src-ip |

## Commands that changed no gradable item

Either PT rejected the command (not in the running-config), or it was accepted but no assessment item records it.

| Command tested | Accepted into running-config? |
|---|---|
| switchport mode dynamic auto | no (rejected or already set) |
| switchport trunk encapsulation isl | no (rejected or already set) |
| switchport trunk encapsulation negotiate | no (rejected or already set) |
| switchport trunk encapsulation dot1q | no (rejected or already set) |
| spanning-tree guard none | no (rejected or already set) |
| spanning-tree port-priority 64 | no (rejected or already set) |
| port-security aging type inactivity | no (rejected or already set) |
| port-security aging type absolute | no (rejected or already set) |
| ip arp inspection limit rate 20 | yes |
| dot1x pae authenticator | no (rejected or already set) |
| authentication port-control auto | no (rejected or already set) |
| spanning-tree mode mst | no (rejected or already set) |
| vtp mode off | no (rejected or already set) |
| vtp version 3 | no (rejected or already set) |
| monitor session 1 (SPAN) | yes |
| udld enable? / errdisable recovery | no (rejected or already set) |
| ip address secondary 10.2.2.1/24 | no (rejected or already set) |
| mac-address 0000.1111.2222 | no (rejected or already set) |
| mtu 1400 | no (rejected or already set) |
| speed 10 | yes |
| speed 100 | yes |
| speed 1000 | yes |
| speed auto | no (rejected or already set) |
| duplex full | no (rejected or already set) |
| duplex half | no (rejected or already set) |
| duplex auto | no (rejected or already set) |
| tx-ring-limit 5 | no (rejected or already set) |
| keepalive 20 | no (rejected or already set) |
| no keepalive | no (rejected or already set) |
| keepalive (back) | no (rejected or already set) |
| ip virtual-reassembly | no (rejected or already set) |
| ip nat inside | no (rejected or already set) |
| ip nat outside | no (rejected or already set) |
| no ip nat outside | no (rejected or already set) |
| ip nat inside (keep) | no (rejected or already set) |
| ip unnumbered (IF2 borrows IF) | no (rejected or already set) |
| ipv6 unnumbered | no (rejected or already set) |
| standby version 2 | yes |
| standby 1 authentication md5 key-string cisco | no (rejected or already set) |
| standby 1 timers 2 7 | yes |
| standby 1 track g0/0/1 30 (or similar) | no (rejected or already set) |
| ip inspect FW in / out | no (rejected or already set) |
| ip ips IPS1 in / out | no (rejected or already set) |
| logging on | no (rejected or already set) |
| console login | no (rejected or already set) |
| console login local | no (rejected or already set) |
| console no login | no (rejected or already set) |
| vty login local | no (rejected or already set) |
| vty exec-timeout 10 0 | no (rejected or already set) |
| security passwords min-length 10 | no (rejected or already set) |
| no ip ftp passive | no (rejected or already set) |
| mac address-table static | no (rejected or already set) |
| config-register 0x2142 | no (rejected or already set) |
| ipv6 host www6 2001:db8::5 | no (rejected or already set) |
| secure boot-image / boot-config | no (rejected or already set) |
| snmp-server host 10.9.9.9 public | no (rejected or already set) |
| aaa new-model | no (rejected or already set) |
| parser view SHOWONLY | no (rejected or already set) |
| no ip cef | no (rejected or already set) |
| ip cef | no (rejected or already set) |
| no ip forward-protocol udp tftp | yes |
| ipv6 unicast-routing | no (rejected or already set) |
| no ip dhcp relay information option (relay off?) | no (rejected or already set) |
| ip dhcp subscriber-id | no (rejected or already set) |
| ip nat pool P2 (prefix-length) | no (rejected or already set) |
| ipv6 nat prefix (NAT64) | no (rejected or already set) |
| ipv6 nat v4v6 / v6v4 static | no (rejected or already set) |
| ipv6 nat v6v4 pool | no (rejected or already set) |
| ospf default-information originate always | no (rejected or already set) |
| ospf log-adjacency-changes | no (rejected or already set) |
| eigrp metric weights / maximum-paths | no (rejected or already set) |
| ipv6 router rip RIPNG | no (rejected or already set) |
| bgp log-neighbor-changes | no (rejected or already set) |
| bgp no synchronization | no (rejected or already set) |
| bgp distance 20 200 200 | no (rejected or already set) |
| ip inspect name FW settings | no (rejected or already set) |
| ip inspect alert-off / audit-trail | no (rejected or already set) |
| ip inspect timers | no (rejected or already set) |
| ip inspect max-incomplete / one-minute | no (rejected or already set) |
| ip ips config location / notify | no (rejected or already set) |
| no ip ips notify log | no (rejected or already set) |
| zone-member security IN-ZONE on interface | no (rejected or already set) |
| isakmp hash sha256 | no (rejected or already set) |
| isakmp authentication rsa-sig | no (rejected or already set) |
| isakmp authentication pre-share | no (rejected or already set) |
| isakmp group 14 | no (rejected or already set) |
| crypto isakmp key + ipv6 address | no (rejected or already set) |
| crypto map on interface | no (rejected or already set) |
| ip flow monitor on interface | yes |
| telephony-service / ephone-dn / ephone | no (rejected or already set) |
| dial-peer voice 1 voip | no (rejected or already set) |
| ephone directory entry | no (rejected or already set) |
| pppoe enable on interface | no (rejected or already set) |
| pppoe-client dial-pool-number 1 | no (rejected or already set) |
| dot1x pae supplicant (router port) | no (rejected or already set) |
| vtp domain CCNA / password / version 2 | no (rejected or already set) |
| ip tcp mss 1400? (ip tcp adjust) | no (rejected or already set) |
| ip tcp synwait-time 10 | no (rejected or already set) |
| license boot level network-advantage | no (rejected or already set) |
| license boot level network-premier | no (rejected or already set) |
