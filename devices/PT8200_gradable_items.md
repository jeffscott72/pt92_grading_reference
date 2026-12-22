# PT8200: every gradable item (Packet Tracer 9.2)

711 distinct gradable items after configuring every feature the experiments cover (1108 raw items on a new device, 2261 after configuration).

Repeated entries are collapsed: `<port>` is any interface, `<line>` any VTY line, and `<...>` one entry of a list (an ACL, a pool, a process). **Values** lists each code and the command that produced it; `default` = value on a new device.

| Status | Items |
|---|---|
| not changed by any tested command | 156 |
| changed by a tested command | 227 |
| appeared when configured | 319 |
| changed as side effect | 9 |

The device's running-config and startup-config are also gradable: `IOS Configuration > Running Configuration > LINES > <line>` holds each config line, and `Entire Config` holds the whole config as text chunks.

## Device Model

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Device Model | Hardware model of the device | text | `PT8200` |  |  |

## Custom Model Name

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Model Name | Custom model name set for the device | text / list (empty by default) | `(empty)` |  |  |

## Device Type

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Device Type | Device category code (0 router, 1 switch, 16 multilayer switch, ...) | 0/1 flag | `0` |  |  |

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
| Ports > <port> > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | text | `(empty)` | `V6`, `(empty)` | ipv6 traffic-filter V6 in / out |
| Ports > <port> > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | text | `(empty)` | `V6`, `(empty)` | ipv6 traffic-filter V6 in / out |
| Ports > <port> > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | 0/1 flag | `1` | `0` = shutdown / subinterface .10 shutdown; `1` = no shutdown / interface tunnel 0 (GRE) | shutdown; no shutdown; subinterface .10 shutdown |
| Ports > <port> > Port Type | Port media code: 5 or 6 = fiber (see the reference's Port Type codes) | number / code | `4`, `5`, `6` | `2` = copper Ethernet (10 Mb); `3` = copper FastEthernet; `4` = copper GigabitEthernet / default; `5` = FIBER FastEthernet / default; `6` = FIBER GigabitEthernet / default; `7` = serial; `14` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP; `15` = interface loopback 0; `16` = port-channel (EtherChannel); `17` = VLAN interface; `25` = tunnel / interface tunnel 0 (GRE); `29` = Virtual-Access | (see codes) |
| Ports > <port> > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | number / code | `14400000` | `600000` = arp timeout 600; `14400000` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | arp timeout 600 |
| Ports > <port> > Bandwidth Auto Negotiate | Speed setting: autoNegotiate=true/false and bandwidth in kbps (speed / bandwidth) | key=value text | `autoNegotiate=true bandwidth=1000000` | `autoNegotiate=false bandwidth=512` = bandwidth 512; `autoNegotiate=true bandwidth=1000000` = default | bandwidth 512 |
| Ports > <port> > Duplex Auto Negotiate | Duplex setting: autoNegotiate=true/false and isFullDuplex=true/false (duplex) | key=value text | `autoNegotiate=true isFullDuplex=true` | `autoNegotiate=true isFullDuplex=true` = default; `autoNegotiate=false isFullDuplex=true` = duplex full; `autoNegotiate=true isFullDuplex=false` = duplex auto; `autoNegotiate=false isFullDuplex=false` = duplex half | duplex full; duplex half; duplex auto |
| Ports > <port> > BIA | Burned-in MAC address | MAC address | `00D0.BAE4.E701`, `00D0.BAE4.E702`, `00D0.BAE4.E703` … |  |  |
| Ports > <port> > MAC Address | MAC address in use (mac-address overrides the BIA) | MAC address | `00D0.BAE4.E701`, `00D0.BAE4.E702`, `00D0.BAE4.E703` … | `0000.1111.2222`, `00D0.BAE4.E702`, `00D0.BAE4.E703` … | mac-address 0000.1111.2222 |
| Ports > <port> > Description | Interface description | text | `(empty)` | `WAN-LINK`, `(empty)` | description WAN-LINK; subinterface .10 description |
| Ports > <port> > Link to  | Device/port this port is cabled to | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Link to <device> > Cable Fault | **Template row** (graded 2026-12-22): the cable's authored fault, on both ends of the cable; appears only while a cable is connected | text | `None` | `None`, `CopperOpen`, `FiberBreak`, `TwoPair`, `OverLengthCopper` (also accepted: `CopperShort`, `SplitPair`, `FiberOverLength`, `FiberDirtyConnector`). Exact, case-sensitive match; a missing cable is Incorrect | no command; the student deletes the cable and draws a new one |
| Ports > <port> > Port Keepalive > Keepalive interval | Keepalive interval, ms | number / code | `10000` |  | created by: bba-group pppoe GLOBAL |
| Ports > <port> > Tx Ring Limit | tx-ring-limit value | number / code | `10` | `5` = tx-ring-limit 5; `10` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | tx-ring-limit 5 |
| Ports > <port> > LLDP Transmit | LLDP transmit on this port (1 on, 0 = no lldp transmit) | 0/1 flag | `1` | `0` = no lldp transmit; `1` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | no lldp transmit |
| Ports > <port> > LLDP Receive | LLDP receive on this port (1 on, 0 = no lldp receive) | 0/1 flag | `1` | `0` = no lldp receive; `1` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | no lldp receive |
| Ports > <port> > Port Up | Line protocol up (1) or down (0) | 0/1 flag | `1`, `0` | `0` = shutdown / subinterface .10 shutdown; `1` = no shutdown / interface tunnel 0 (GRE) | shutdown; no shutdown; subinterface .10 shutdown |
| Ports > <port> > IP Address | IPv4 / IPv6 address | IPv4 address | `0.0.0.0` | `10.1.1.1`, `0.0.0.0`, `172.16.0.1` | ip address 10.1.1.1/24 + no shutdown |
| Ports > <port> > Subnet Mask | IPv4 subnet mask | IPv4 address | `0.0.0.0` | `255.255.255.0`, `0.0.0.0`, `255.255.255.252` | ip address 10.1.1.1/24 + no shutdown |
| Ports > <port> > IPv6 Enable | ipv6 enable on the interface (1 yes) | 0/1 flag | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `1` = ipv6 enable | ipv6 enable |
| Ports > <port> > Auto Config | ipv6 address autoconfig (1 yes) | 0/1 flag | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `1` = ipv6 address autoconfig | ipv6 address autoconfig |
| Ports > <port> > Link Local | IPv6 link-local address | text | `0.0.0.0` | `FE80::1`, `0.0.0.0` | ipv6 address fe80::1 link-local; ipv6 address link-local (g0/0/2); subinterface .10 ipv6 address |
| Ports > <port> > Ipv6 Addresses | List of IPv6 address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Ipv6 Address | List of IPv6 address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > mtu | Interface MTU (mtu) | number / code | `1500` | `1400` = mtu 1400; `1476` = interface tunnel 0 (GRE); `1500` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP; `1514` = interface loopback 0 | mtu 1400 |
| Ports > <port> > ip mtu | IP MTU (ip mtu) | number / code | `1500` | `0` = mtu 1400 (side effect); `1300` = ip mtu 1300; `1500` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | ip mtu 1300 |
| Ports > <port> > ipv6 mtu | IPv6 MTU (ipv6 mtu), 0 = not set | number / code | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `1280` = ipv6 mtu 1280 | ipv6 mtu 1280 |
| Ports > <port> > PPP Authentication | Legacy PPP authentication field (stays 2; use PPP > Authentication) | number / code | `2` | `2` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > DHCP client enable | Interface gets its address by DHCP (ip address dhcp) | 0/1 flag | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `1` = ip address dhcp (side effect) | ip address dhcp |
| Ports > <port> > IP Unnumberred Port | Interface borrowed by ip unnumbered | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > IPv6 Unnumberred Port | Interface borrowed by ipv6 unnumbered | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > PPPOE Enabled | PPPoE server enabled on the interface (pppoe enable group X) | 0/1 flag | `0` | `0` = default; `1` = pppoe enable on interface | pppoe enable on interface |
| Ports > <port> > PPPOE Dial Pool Num List | PPPoE client dial-pool numbers | 0/1 flag | `(empty)` | `1` = pppoe-client dial-pool-number 1 | pppoe-client dial-pool-number 1 |
| Ports > <port> > PPPOE Group | BBA group used by pppoe enable | text | `(empty)` | `(empty)`, `global` | pppoe enable on interface |
| Ports > <port> > dot1x enabled | 802.1X supplicant on a router port | 0/1 flag | `0` |  |  |
| Ports > <port> > dot1x username | 802.1X username | text / list (empty by default) | `(empty)` |  |  |
| Ports > <port> > dot1x password | 802.1X password | text / list (empty by default) | `(empty)` |  |  |
| Ports > <port> > ND Suppressed RA | ipv6 nd ra suppress (1 = RAs suppressed) | 0/1 flag | `0` | `0` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP; `1` = ipv6 nd ra suppress / interface tunnel 0 (GRE) | ipv6 nd ra suppress |
| Ports > <port> > ND IPv6 DNS Addresses | List of RA DNS server (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > CDP Enabled | CDP on (1) / off (0) (cdp enable / cdp run) | 0/1 flag | `1` | `0` = no cdp enable; `1` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | no cdp enable |
| Ports > <port> > NAT | NAT role of the interface | number / code | `0` | `0` = none / no ip nat outside; `1` = ip nat inside / ip nat inside; `2` = ip nat outside / ip nat outside | ip nat inside; ip nat outside; no ip nat outside |
| Ports > <port> > IPv6 NAT | ipv6 nat on the interface (NAT64) | 0/1 flag | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `1` = ipv6 nat | ipv6 nat |
| Ports > <port> > IKEv1 Enable | IKEv1 enabled on the interface | 0/1 flag | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > IPv6 NAT Prefix | NAT64 prefix on the interface | text | `0.0.0.0/0-` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Hot Standby | List of HSRP group (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Bandwidth Info | Bandwidth used by routing metrics, kbps (bandwidth / speed) | number / code | `1000000`, `100000` | `100` = interface tunnel 0 (GRE); `512` = bandwidth 512; `100000` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP; `1000000` = default; `8000000` = interface loopback 0 | bandwidth 512 |
| Ports > <port> > Delay | Interface delay, tens of microseconds (delay) | number / code | `10` | `10` = default; `100` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP; `2000` = delay 200; `5000` = interface loopback 0; `50000` = interface tunnel 0 (GRE) | delay 200 |
| Ports > <port> > EIGRP Hello Interval | List of EIGRP AS (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > EIGRPV6 Hello Interval | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > RIP Split Horizon | RIP split horizon on (1) / off (0) | 0/1 flag | `1` | `0` = no ip split-horizon (side effect); `1` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP | no ip split-horizon |
| Ports > <port> > Eigrpv6 Summary Address | List of EIGRPv6 summary (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > EIGRP Summary Addresses | List of EIGRP summary (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Helper Address | List of helper address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Ip Inspect In | CBAC rule applied inbound (ip inspect X in) | text | `(empty)` | `FW`, `(empty)` | ip inspect FW in / out |
| Ports > <port> > Ip Inspect Out | CBAC rule applied outbound | text | `(empty)` | `FW`, `(empty)` | ip inspect FW in / out |
| Ports > <port> > OSPF Port Autthentication | OSPF authentication type on the interface (ip ospf authentication ...) | number / code | `4` | `0` = null / ip ospf authentication null; `1` = plain text / ip ospf authentication; `2` = message-digest / ip ospf authentication message-digest; `3` = key-chain / ip ospf authentication key-chain KC; `4` = none configured (default) / no ip ospf authentication | ip ospf authentication; ip ospf authentication message-digest; ip ospf authentication null |
| Ports > <port> > OSPF Authentication Key | OSPF plain-text key (ip ospf authentication-key) | text | `(empty)` | `cisco`, `(empty)` | ip ospf authentication-key cisco |
| Ports > <port> > OSPF Authentication Key Type | Encryption type of the OSPF key (0 clear, 7 = service password-encryption) | number / code | `0` | `0` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `7` = service password-encryption (side effect) | service password-encryption |
| Ports > <port> > OSPF Authentication Key Chain | Key chain used for OSPF authentication | text / list (empty by default) | `(empty)` |  | ip ospf authentication key-chain KC |
| Ports > <port> > OSPF Cost | OSPF cost (ip ospf cost, or computed) | number / code | `1` | `1` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP; `50` = ip ospf cost 50; `195` = bandwidth 512 (side effect); `1000` = interface tunnel 0 (GRE) | ip ospf cost 50 |
| Ports > <port> > OSPF Dead Interval | OSPF dead interval, seconds | number / code | `40` | `20` = ip ospf dead-interval 20; `40` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `120` = interface loopback 0 | ip ospf dead-interval 20 |
| Ports > <port> > OSPF Hello Interval | OSPF hello interval, seconds | number / code | `10` | `5` = ip ospf hello-interval 5; `10` = interface tunnel 0 (GRE) / subinterface .10 dot1Q 10 + IP; `30` = interface loopback 0 | ip ospf hello-interval 5 |
| Ports > <port> > OSPF Message Digest Key | List of key ID (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > RIPv6 | List of RIPng process (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Eigrpv6 | List of EIGRPv6 AS (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > OSPFv3 | OSPFv3 settings on the interface (ipv6 ospf X area Y) | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > OSPF Priority | OSPF DR priority | 0/1 flag | `1` | `0` = ip ospf priority 0 / interface tunnel 0 (GRE); `1` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP | ip ospf priority 0 |
| Ports > <port> > Ospf Network Type | OSPF network type | number / code | `5` | `0` = point-to-point / ip ospf network point-to-point; `5` = default (broadcast on Ethernet) / no ip ospf network | ip ospf network point-to-point; no ip ospf network |
| Ports > <port> > Ips In | IPS rule applied inbound | text | `(empty)` | `IPS1`, `(empty)` | ip ips IPS1 in / out |
| Ports > <port> > Ips Out | IPS rule applied outbound | text | `(empty)` | `IPS1`, `(empty)` | ip ips IPS1 in / out |
| Ports > <port> > Zone Member | Security zone of the interface (zone-member security X) | text | `(empty)` | `(empty)`, `IN-ZONE` | zone-member security IN-ZONE on interface |
| Ports > <port> > Keepalive | Keepalive on (1) / off (0) | 0/1 flag | `1` |  |  |
| Ports > <port> > IP Proxy-ARP | Proxy ARP on (1) / off (0) | 0/1 flag | `1` | `0` = no ip proxy-arp (side effect); `1` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP | no ip proxy-arp |
| Ports > <port> > Crypto Map | Crypto map applied to the interface | text | `(empty)` | `CMAP`, `(empty)` | crypto map on interface |
| Ports > <port> > Virtual Reassembly | ip virtual-reassembly (1 on) | 0/1 flag | `0` |  |  |
| Ports > <port> > Default IP Address Pool | peer default ip address pool | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Default IPv6 Address Pool | peer default ipv6 pool | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > IP Eigrp Authentication | EIGRP authentication on the interface | text / list (empty by default) | `(empty)` |  | created by: interface tunnel 0 (GRE); bba-group pppoe GLOBAL |
| Ports > <port> > Ipv6 Addresses > <IPv6 address> > IP Address | IPv4 / IPv6 address | text | (appears only when configured) | `2001:DB8:1::1`, `2001:DB8:2::1` | ipv6 address link-local (g0/0/2) |
| Ports > <port> > Ipv6 Addresses > <IPv6 address> > Prefix | IPv6 prefix length / prefix | number / code | (appears only when configured) | `64` = ipv6 address 2001:db8:1::1/64 / ipv6 address 2001:db8:2::/64 eui-64; `128` = loopback ipv6 | created by: ipv6 address 2001:db8:1::1/64; ipv6 address 2001:db8:2::/64 eui-64 |
| Ports > <port> > Ipv6 Addresses > <IPv6 address> > Type | IPv6 address type code | number / code | (appears only when configured) | `0` = global unicast / ipv6 address 2001:db8:1::1/64; `1` = anycast / ipv6 address anycast (g0/0/2); `2` = eui-64 / ipv6 address 2001:db8:2::/64 eui-64; `5` = general-prefix based / ipv6 address general-prefix (g0/0/2) | (see codes) |
| Ports > <port> > Ipv6 Address > <IPv6 address> > IP Address | IPv4 / IPv6 address | text | (appears only when configured) | `2001:DB8:1::1`, `2001:DB8:2::1` | created by: ipv6 address 2001:db8:1::1/64; ipv6 address 2001:db8:2::/64 eui-64 |
| Ports > <port> > Ipv6 Address > <IPv6 address> > Prefix | IPv6 prefix length / prefix | number / code | (appears only when configured) | `64` = ipv6 address 2001:db8:1::1/64 / ipv6 address 2001:db8:2::/64 eui-64; `128` = loopback ipv6 | created by: ipv6 address 2001:db8:1::1/64; ipv6 address 2001:db8:2::/64 eui-64 |
| Ports > <port> > Ipv6 Address > <IPv6 address> > Type | IPv6 address type code | number / code | (appears only when configured) | `0` = global unicast / ipv6 address 2001:db8:1::1/64; `1` = anycast / ipv6 address anycast (g0/0/2); `2` = eui-64 / ipv6 address 2001:db8:2::/64 eui-64; `5` = general-prefix based / ipv6 address general-prefix (g0/0/2) | (see codes) |
| Ports > <port> > DHCPv6 Server > <DHCPv6 pool on the interface> | One entry per DHCPv6 pool on the interface; the value is the entry's text | text | (appears only when configured) | `POOL6` | created by: ipv6 dhcp server POOL6; ipv6 dhcp pool stateless + ipv6 nd other-config-flag |
| Ports > <port> > ND IPv6 DNS Addresses > <RA DNS server> | One entry per RA DNS server; the value is the entry's text | text | (appears only when configured) | `2001:DB8::53` | created by: ipv6 nd ra dns server 2001:db8::53 |
| Ports > <port> > Hot Standby > <HSRP group> > Priority  | HSRP priority | number / code | (appears only when configured) | `100` = standby 1 ip 10.1.1.254 / standby 2 ipv6 autoconfig; `110` = standby 1 priority 110 / preempt; `150` = standby 5 priority 150 | standby 1 priority 110 / preempt; standby 5 priority 150 |
| Ports > <port> > Hot Standby > <HSRP group> > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off / standby 1 ip 10.1.1.254; `1` = standby N preempt / standby 1 priority 110 / preempt | standby 1 priority 110 / preempt; standby 5 preempt; no standby 5 preempt |
| Ports > <port> > Hot Standby > <HSRP group> > Virtual IP  | HSRP virtual IP | text | (appears only when configured) | `10.1.1.254`, `FE80::5:73FF:FEA0:2` | created by: standby 1 ip 10.1.1.254; standby 2 ipv6 autoconfig |
| Ports > <port> > EIGRP Hello Interval > <EIGRP AS> | One entry per EIGRP AS; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = ip hello-interval eigrp 10 3 | created by: ip hello-interval eigrp 10 3 |
| Ports > <port> > EIGRPV6 Hello Interval > <EIGRPv6 AS> | One entry per EIGRPv6 AS; the value is the entry's text | number / code | (appears only when configured) | `3` = ipv6 hello-interval eigrp 20 3 | created by: ipv6 hello-interval eigrp 20 3 |
| Ports > <port> > Eigrpv6 Summary Address > <EIGRPv6 summary> > 2001:DB8::/32 | (meaning inferred from the item name) | text | (appears only when configured) | `2001:DB8::/32` | created by: ipv6 summary-address eigrp 20 2001:db8::/32 |
| Ports > <port> > EIGRP Summary Addresses > <EIGRP summary> > 10.0.0.0 255.0.0.0 5 | (meaning inferred from the item name) | text | (appears only when configured) | `10.0.0.0 255.0.0.0 5` | created by: ip summary-address eigrp 10 10.0.0.0/8 |
| Ports > <port> > Helper Address > <helper address> | One entry per helper address; the value is the entry's text | IPv4 address | (appears only when configured) | `10.9.9.9` | created by: ip helper-address 10.9.9.9; subinterface .10 helper-address |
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
| Ports > <port> > DHCPV6 Client > <prefix name> | **Template row** (graded 2026-12-22): prefix name of the DHCPv6 PD client | text | (appears only when configured) | `MYPD`. Case-sensitive | ipv6 dhcp client pd MYPD |
| Ports > <port> > Hold Queue | **Template row** (graded 2026-12-22): output hold queue | number | (appears only when configured) | `100`. `hold-queue … in` is rejected | hold-queue 100 out |
| Ports > <port> > Service Policy Input | **Template row** (graded 2026-12-22): QoS policy applied inbound | text | (appears only when configured) | `PM`. Case-sensitive | service-policy input PM |
| Ports > <serial port>.<n> > Type (Point-to-Point/ MultiPoint) | **Template row** (graded 2026-12-22): Frame Relay subinterface type (needs a serial module such as NIM-2T) | number / code | (appears only when configured) | `1` point-to-point, `0` multipoint | interface Serial0/1/0.102 point-to-point |
| Ports > <serial port>.<n> > DLCI > <DLCI> | **Template row** (graded 2026-12-22): DLCI of the subinterface; the DLCI is also the entry's name, so another DLCI fails it | number | (appears only when configured) | `102` | frame-relay interface-dlci 102 |
| Ports > <port> > IP Eigrp Authentication > Autonomous-System > MD5 | EIGRP MD5 authentication (1 on) | 0/1 flag | (appears only when configured) | `1` = ip authentication mode eigrp 10 md5 + key-chain | created by: ip authentication mode eigrp 10 md5 + key-chain |
| Ports > <port> > IP Eigrp Authentication > Autonomous-System > Keychain | EIGRP key chain | text | (appears only when configured) | `KC` | created by: ip authentication mode eigrp 10 md5 + key-chain |
| Ports > <port> > PPP > Authentication | PPP authentication | number / code | (appears only when configured) | `0` = none; `1` = chap; `2` = pap; `3` = pap chap; `4` = chap pap | (see codes) |
| Ports > <port> > PPP > PPP PAP Sent Username | ppp pap sent-username | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > PPP > PPP PAP Password | PAP password | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > PPP > PPP CHAP Hostname | ppp chap hostname | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > PPP > PPP CHAP Password | ppp chap password | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: bba-group pppoe GLOBAL |
| Ports > <port> > Port number | Tunnel port number | number / code | (appears only when configured) | `4` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Source | Tunnel source interface/address | text | (appears only when configured) | `GigabitEthernet0/0/0` | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Destination | Tunnel destination / exporter destination | IPv4 address | (appears only when configured) | `203.0.113.2` | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Mode | Tunnel mode (gre ip, ...) | text | (appears only when configured) | `gre ip` | created by: interface tunnel 0 (GRE) |
| Ports > <port> > Encapsulation | (meaning inferred from the item name) | text | (appears only when configured) | `EthernetEncapProcess` = subinterface .10 dot1Q 10 + IP / subinterface .20 dot1Q 20 + IP | created by: subinterface .10 dot1Q 10 + IP; subinterface .20 dot1Q 20 + IP |
| Ports > <port> > DHCPV6 Client >  | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) |  | created by: ipv6 address dhcp (client) |
| Ports > <port>.<n> > Encapsulation | **Template row** (graded 2026-12-21): encapsulation process of a dot1Q subinterface | text | (appears only when configured) | `EthernetEncapProcess` on every dot1Q subinterface | created by: interface <port>.<n> + encapsulation dot1Q <n> |
| Ports > <port>.<n> > 802.1Q > VLAN ID | **Template row** (graded 2026-12-21): VLAN of `encapsulation dot1Q` on this subinterface | number | (appears only when configured) | `10` = encapsulation dot1Q 10; `99` = encapsulation dot1Q 99 native. Wrong VLAN: Incorrect | encapsulation dot1Q <vlan> [native] |
| Ports > <port>.<n> > 802.1Q > Native VLAN | **Template row** (graded 2026-12-21): the parent port's native VLAN, repeated on every subinterface | number | (appears only when configured) | `99` on .10 and .99 when .99 is `encapsulation dot1Q 99 native`; `1` when no subinterface is native (`0` on a fresh device). Wrong or missing `native`: Incorrect on every subinterface | encapsulation dot1Q <vlan> native (any subinterface of the port) |
| Ports > <port>.<n> > Hot Standby > Standby  <group> > Priority  | **Template row** (graded 2026-12-21): HSRP priority on a subinterface. ID has two spaces after `Standby` and a trailing space | number | (appears only when configured) | `150` = standby 10 priority 150; `100` default. Wrong priority: Incorrect | standby <group> priority <n> |
| Ports > <port>.<n> > Hot Standby > Standby  <group> > Preempt  | **Template row** (graded 2026-12-21): HSRP preempt on a subinterface (1 on) | 0/1 flag | (appears only when configured) | `1` = standby 10 preempt; `0` = off. Missing preempt: Incorrect | standby <group> preempt |
| Ports > <port>.<n> > Hot Standby > Standby  <group> > Virtual IP  | **Template row** (graded 2026-12-21): HSRP virtual IP on a subinterface. The group number is in the path, so a wrong group fails all three | IPv4 address | (appears only when configured) | `10.10.10.254` = standby 10 ip 10.10.10.254. Wrong VIP or group: Incorrect | standby <group> ip <addr> |

## Custom Variables

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Variables > PT_MODEL | Custom variable: model name | text | `PT8200` |  |  |
| Custom Variables > PT_VERSION | Custom variable: model version | text | `17.6.3` |  |  |

## Physical Location

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Physical Location | Location path in the physical workspace (city, building, closet, rack) | text | `Intercity,Home City,Corporate Office,Main Wir…` |  |  |

## Enable Secret

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Enable Secret | enable secret (hashed) | text | `(empty)` | `$1$mERr$9cTjUIEqNGurQiFU.ZeCi1` | enable secret class |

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
| Host Name | Device hostname | text | `Router` | `R1` | hostname R1; hostname change after save |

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

## Startup Config

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Startup Config | Number of lines in the saved startup-config (0 = never saved / erased). Set by copy running-config startup-config; the saved lines are under IOS Configuration > Startup Configuration > LINES | number / code | `0` | `0` = erase startup-config / default; `74` = copy running-config startup-config / copy run start (again) | copy running-config startup-config; erase startup-config; copy run start (again) |

## CDP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| CDP > CDP Enabled | CDP on (1) / off (0) (cdp enable / cdp run) | 0/1 flag | `1` | `0` = no cdp run; `1` = cdp run / default | no cdp run; cdp run |

## DNS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DNS > IP Domain Name | ip domain-name | text | `(empty)` | `ccna.com` | ip domain-name ccna.com; ip domain name ccna.com (no hyphen); ip domain-name lab.local (hyphen) |
| DNS > IP Domain Lookup | ip domain-lookup (1 on, 0 = no ip domain-lookup) | 0/1 flag | `1` | `0` = no ip domain-lookup / no ip domain lookup (no hyphen); `1` = ip domain lookup (back) / default | no ip domain-lookup; no ip domain lookup (no hyphen); ip domain lookup (back) |
| DNS > IP Name Server | DNS server (ip name-server) | IPv4 address | `0.0.0.0` | `8.8.8.8` | ip name-server 8.8.8.8 |
| DNS > IPv6 Name Server | IPv6 DNS server | text | `0.0.0.0` | `2001:4860::8888` | ip name-server 2001:4860::8888 (v6) |
| DNS > IP	Host Header | List of static host entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DNS > IPv6 Host Header | List of static IPv6 host entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DNS > IP	Host Header > <static host entry> | One entry per static host entry; the value is the entry's text | IPv4 address | (appears only when configured) | `10.5.5.5` | created by: ip host www 10.5.5.5 |

## LICENSES

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| LICENSES > <license package> > LICENSE DISABLED | License state code for this technology package | number / code | `0` | `0` = license boot level network-premier / default; `2` = license boot level network-advantage / license boot level network-premier | license boot level network-advantage; license boot level network-premier |
| LICENSES > <license package> > TECH PACKAGE | Technology package name | text | `network-premier`, `network-advantage`, `network-essentials` … |  |  |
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
| Console Line > Login | Login method on the line | number / code | `0` | `0` = no login / console no login; `1` = login (password) / console login; `2` = login local / console login local | console login; console login local; console no login |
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
| VTY Lines > <line> > Login | Login method on the line | number / code | `1` | `0` = no login / vty no login; `1` = login (password) / vty login authentication VTY (side effect); `2` = login local / vty login local | vty login local; vty no login |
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

## Config-Register

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Config-Register | Configuration register, decimal (0x2102 = 8450) | number / code | `8450` |  |  |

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
| Security Password Min-Length | security passwords min-length | number / code | `0` | `0` = default; `8` = security password min-length 8 (singular); `10` = security passwords min-length 10 | security passwords min-length 10; security password min-length 8 (singular) |

## Clock Timezone

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Clock Timezone | clock timezone | text | `(empty)` | `EST` | clock timezone EST -5 |

## Boot System

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Boot System | List of boot system entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Boot System > <boot system entry> | One entry per boot system entry; the value is the entry's text | text | (appears only when configured) | `flash c8000be-mono-universalk9.17.06.03a.SPA.…` | created by: boot system flash:image.bin |

## IP Domain Name

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| IP Domain Name | ip domain-name | text | `(empty)` | `ccna.com` | ip domain-name ccna.com; ip domain name ccna.com (no hyphen); ip domain-name lab.local (hyphen) |

## Flash Files

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Flash Files > <flash file> | One entry per flash file; the value is the entry's text | text | `c8000be-mono-universalk9.17.06.03a.SPA.pkg`, `sigdef-category.xml`, `sigdef-default.xml` | `.runcfg-20261217-202938.ar`, `c8000be-mono-universalk9.17.06.03a.SPA.pkg`, `sigdef-category.xml` … | created by: secure boot-image / boot-config |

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
| User Names > <local user> | One entry per local user; the value is the entry's text | text | (appears only when configured) | `bob `, `admin ` | username bob password cisco |

## AAA

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| AAA > Authentication | PPP authentication | text / list (empty by default) | `(empty)` |  |  |
| AAA > New-model | aaa new-model (1 on) | 0/1 flag | `0` | `0` = default; `1` = aaa new-model / parser view (after aaa new-model) (side effect) | aaa new-model |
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
| Security > Crypto Key | RSA key pair exists (1 yes) | 0/1 flag | `1` | `0` = crypto key zeroize rsa; `1` = crypto key generate rsa 2048 / default | crypto key zeroize rsa; crypto key generate rsa 2048 |
| Security > Boot Config | secure boot-config archive file | text | `(empty)` | `flash:/.runcfg-20261217-202938.ar` | secure boot-image / boot-config |
| Security > Boot Image | secure boot-image file | text | `(empty)` | `flash:/c8000be-mono-universalk9.17.06.03a.SPA…` | secure boot-image / boot-config |
| Security > Modulus Bits | RSA modulus size | number / code | `2048` | `0` = crypto key zeroize rsa; `2048` = crypto key generate rsa 2048 / default | crypto key zeroize rsa; crypto key generate rsa 2048 |

## SSH Server

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| SSH Server > SSH Server Version | ip ssh version (0 = not set) | number / code | `2` | `0` = not set; `1` = version 1 / ip ssh version 1; `2` = version 2 / ip ssh version 2 (back) | ip ssh version 1; ip ssh version 2 (back) |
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
| Routes > IP Routing | ip routing (1 on) | 0/1 flag | `1` | `0` = no ip routing; `1` = ip routing / default | no ip routing; ip routing |
| Routes > IP Cef | ip cef (1 on) | 0/1 flag | `1` | `0` = no ip routing (side effect); `1` = ip cef / default | ip cef |
| Routes > IP Default-gateway | ip default-gateway | IPv4 address | `0.0.0.0` | `10.1.1.2` | ip default-gateway 10.1.1.2 |
| Routes > Forward Protocols > <forwarded UDP protocol> | One entry per forwarded UDP protocol; the value is the entry's text | text | `time`, `tacacs`, `domain` … |  |  |
| Routes > Static Routes > <static route> | One entry per static route; the value is the entry's text | text | (appears only when configured) | `0.0.0.0-0-10.1.1.2-0`, `192.168.5.0-24-GigabitEthernet0/0/0-0`, `192.168.6.0-24-GigabitEthernet0/0/0-0` | created by: ip route 0.0.0.0/0 10.1.1.2; ip route 192.168.5.0/24 exit-interface AD 5 |
| Routes > Static RoutesV2 > <static route (v2 format)> | One entry per static route (v2 format); the value is the entry's text | text | (appears only when configured) | `0.0.0.0-0-10.1.1.2-0-1`, `192.168.5.0-24-GigabitEthernet0/0/0-0-5`, `192.168.6.0-24-GigabitEthernet0/0/0-0-1` | created by: ip route 0.0.0.0/0 10.1.1.2; ip route 192.168.5.0/24 exit-interface AD 5 |
| Routes > Default Networks > <default network> | One entry per default network; the value is the entry's text | IPv4 address | (appears only when configured) | `10.0.0.0` | created by: ip default-network 10.0.0.0 |

## Routesv6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Routesv6 > Ipv6 Unicast Routing | ipv6 unicast-routing (1 on) | 0/1 flag | `0` | `0` = default; `1` = ipv6 rip RIPNG enable (side effect) / ipv6 neighbor static (side effect) | ipv6 rip RIPNG enable; ipv6 neighbor static |
| Routesv6 > Static Routes | List of static route (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routesv6 > Static RoutesV2 | List of static route (v2 format) (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routesv6 > Default Networks | List of default network (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Routesv6 > Static Routes > <static route> | One entry per static route; the value is the entry's text | text | (appears only when configured) | `::-0-2001:DB8:1::2-0`, `2001:DB8:9::-64-GigabitEthernet0/0/0-0` | created by: ipv6 route ::/0 2001:db8:1::2; ipv6 route 2001:db8:9::/64 exit-interface |
| Routesv6 > Static RoutesV2 > <static route (v2 format)> | One entry per static route (v2 format); the value is the entry's text | text | (appears only when configured) | `::-0-2001:DB8:1::2-0-1`, `2001:DB8:9::-64-GigabitEthernet0/0/0-0-1` | created by: ipv6 route ::/0 2001:db8:1::2; ipv6 route 2001:db8:9::/64 exit-interface |

## DHCP Snooping

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Snooping > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `0` |  |  |
| DHCP Snooping > MAC Address | MAC address in use (mac-address overrides the BIA) | 0/1 flag | `1` |  |  |
| DHCP Snooping > Option 82 Inserted | DHCP snooping inserts option 82 (1 yes) | 0/1 flag | `1` |  |  |
| DHCP Snooping > Option 82 Trusted | ip dhcp snooping information option allow-untrusted (1 yes) | 0/1 flag | `0` |  |  |
| DHCP Snooping > VLANs | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## Dynamic Arp Inspection

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Dynamic Arp Inspection > DAI Vlans | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Dynamic Arp Inspection > DAI Validate > Src-Mac | ip arp inspection validate src-mac (1 on) | 0/1 flag | `0` |  |  |
| Dynamic Arp Inspection > DAI Validate > Dst-Mac | ip arp inspection validate dst-mac (1 on) | 0/1 flag | `0` |  |  |
| Dynamic Arp Inspection > DAI Validate > Ip | ip arp inspection validate ip (1 on) | 0/1 flag | `0` |  |  |
| Dynamic Arp Inspection > DAI Validate > Ip Allow Zeros | validate ip allow zeros (1 on) | 0/1 flag | `0` |  |  |
| Dynamic Arp Inspection > DAI Ports | List of port (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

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
| NAT > Inside Source List > <inside source list rule> | One entry per inside source list rule; the value is the entry's text | text | (appears only when configured) | `P`, `P2`, `GigabitEthernet0/0/0` | created by: ip nat inside source list 1 pool P; ip nat inside source list 2 pool P2 overload |
| NAT > Outside Source List > <outside source list rule> | One entry per outside source list rule; the value is the entry's text | text | (appears only when configured) | `P` | created by: ip nat outside source list |
| NAT > Inside Source Static > <static inside NAT entry> | One entry per static inside NAT entry; the value is the entry's text | text | (appears only when configured) | `10.1.1.5 203.0.113.5 `, `tcp 10.1.1.6 80 203.0.113.6 8080 ` | created by: ip nat inside source static 10.1.1.5 203.0.113.5; ip nat inside source static tcp (port forward) |
| NAT > Outside Source Static > <static outside NAT entry> | One entry per static outside NAT entry; the value is the entry's text | text | (appears only when configured) | `203.0.113.9 10.1.1.9 ` | created by: ip nat outside source static |

## NATV6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NATV6 > PREFIX > PREFIX IP | NAT64 prefix | text | `0.0.0.0` | `2001:DB8:64::` | ipv6 nat prefix (NAT64) |
| NATV6 > PREFIX > PREFIX MASK | NAT64 prefix mask | text | `0.0.0.0` | `FFFF:FFFF:FFFF:FFFF:FFFF:FFFF::` | ipv6 nat prefix (NAT64) |
| NATV6 > Pools | List of pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NATV6 > Inside Source List | List of inside source list rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NATV6 > Inside Source Static | List of static inside NAT entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| NATV6 > Pools > <pool> | One entry per pool; the value is the entry's text | text | (appears only when configured) | `P64` | created by: ipv6 nat v6v4 pool |
| NATV6 > Inside Source Static > <static inside NAT entry> | One entry per static inside NAT entry; the value is the entry's text | text | (appears only when configured) | `203.0.113.50 2001:DB8:1::5 `, `10.1.1.7 2001:DB8:64::7 ` | created by: ipv6 nat v4v6 / v6v4 static |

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
| DHCP > Pools > <pool> > Max Users | Addresses available in the pool | number / code | (appears only when configured) | `256` = ip dhcp pool LAN (all options) / dhcp pool lease 7; `512` = ip dhcp pool HOST reservation | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP > Pools > <pool> > TFTP Server | Pool option 150 TFTP server | IPv4 address | (appears only when configured) | `10.1.1.5`, `0.0.0.0` | dhcp pool option 150 |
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
| DHCP Server > Pools > <pool> > Max Users | Addresses available in the pool | number / code | (appears only when configured) | `256` = ip dhcp pool LAN (all options) / dhcp pool lease 7; `512` = ip dhcp pool HOST reservation | created by: ip dhcp pool LAN (all options); ip dhcp pool HOST reservation |
| DHCP Server > Pools > <pool> > TFTP Server | Pool option 150 TFTP server | IPv4 address | (appears only when configured) | `10.1.1.5`, `0.0.0.0` | dhcp pool option 150 |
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
| VTP > Domain Name | Domain name | text / list (empty by default) | `(empty)` |  |  |
| VTP > VTP Mode | VTP mode | number / code | `0` | `0` = server; `1` = client; `2` = transparent | (see codes) |
| VTP > VTP Password | VTP password | text / list (empty by default) | `(empty)` |  |  |
| VTP > VTP Version | VTP version | 0/1 flag | `1` |  |  |

## OSPF

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| OSPF | List of OSPF process (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| OSPF > <OSPF process> > Router ID | Router ID | IPv4 address | (appears only when configured) | `1.1.1.1` | g0/0/1 ip + standby 5 ip |
| OSPF > <OSPF process> > Area Authentication > <area> | One entry per area; the value is the entry's text | number / code | (appears only when configured) | `0` = router ospf 1 basics / ospf area 2 nssa; `1` = ospf area 0 authentication / area 0 authentication; `2` = ospf area 0 authentication message-digest / area 0 authentication message-digest | ospf area 0 authentication; ospf area 0 authentication message-digest; area 0 authentication |
| OSPF > <OSPF process> > Auto Cost | auto-cost reference-bandwidth, Mbps | number / code | (appears only when configured) | `100` = router ospf 1 basics / router ospf 5 base; `1000` = ospf auto-cost reference-bandwidth 1000 | ospf auto-cost reference-bandwidth 1000 |
| OSPF > <OSPF process> > Distances > <distance> | One entry per distance; the value is the entry's text | text | (appears only when configured) | `intra-area 100 inter-area 100 external 100` | ospf distance 100 |
| OSPF > <OSPF process> > Area > <OSPF area> > Area Status | Area type (stub, stub no-summary, nssa) | text | (appears only when configured) | `(empty)`, `1 stub no-summary`, `2 nssa` | ospf area 1 stub; ospf area 1 stub no-summary |
| OSPF > <OSPF process> > Area > <OSPF area> > Virtual Link | Virtual link | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: router ospf 1 basics; ospf area 2 nssa |
| OSPF > <OSPF process> > Area > <OSPF area> > Area Default Cost | area default-cost | number / code | (appears only when configured) | `1` = ospf area 1 stub / ospf area 2 nssa; `20` = ospf area 1 default-cost 20 | ospf area 1 default-cost 20 |
| OSPF > <OSPF process> > Area Range > <area range> | One entry per area range; the value is the entry's text | text | (appears only when configured) | `1 10.2.0.0 255.255.0.0` | created by: ospf area 1 range |
| OSPF > <OSPF process> > Default Information | default-information originate (1 on) | 0/1 flag | (appears only when configured) | `0` = router ospf 1 basics / router ospf 5 base; `1` = ospf default-information originate | ospf default-information originate |
| OSPF > <OSPF process> > Log Adjacengy Changes | log-adjacency-changes present | text | (appears only when configured) | `Log Adjacengy Changes` | created by: router ospf 1 basics; router ospf 5 base |
| OSPF > <OSPF process> > Passive Interface > <interface> | One entry per interface; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = router ospf 1 basics / ospf no passive-interface; `1` = ospf passive-interface / ospf passive-interface default | ospf passive-interface; ospf passive-interface default; ospf no passive-interface |
| OSPF > <OSPF process> > Networks > <network statement> | One entry per network statement; the value is the entry's text | text | (appears only when configured) | `10.2.2.0 0.0.0.255 1`, `10.1.1.0 0.0.0.255 0` | created by: router ospf 1 basics; router ospf 5 base |
| OSPF > <OSPF process> > Redistribution > <redistributed source> | One entry per redistributed source; the value is the entry's text | text | (appears only when configured) | `Static`, `Connected` | created by: ospf redistribute static subnets; ospf redistribute connected |
| OSPF > <OSPF process> > Area Range | List of area range (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: router ospf 1 basics; router ospf 5 base |
| OSPF > <OSPF process> > Redistribution | List of redistributed source (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: router ospf 1 basics; router ospf 5 base |
| OSPF > <OSPF process> > Area > <OSPF area> > Virtual Link > 2.2.2.2 | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) |  | created by: area 16 virtual-link 2.2.2.2 |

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
| NDV6 > General Prefixes > <IPv6 general prefix> | One entry per IPv6 general prefix; the value is the entry's text | text | (appears only when configured) | `GP-2001:DB8:100::-48` | created by: ipv6 general-prefix GP 2001:db8:100::/48; ipv6 address general-prefix (g0/0/2) |
| NDV6 > Neighbors > <neighbor> > IPv6 Address | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) |  | created by: ipv6 neighbor static |
| NDV6 > Neighbors > <neighbor> > Mac Address | (meaning inferred from the item name) | text / list (empty by default) | (appears only when configured) |  | created by: ipv6 neighbor static |

## DHCPv6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCPv6 > DHCPv6 Pools | List of DHCPv6 pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCPv6 > Local Pools | List of IPv6 local pool (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Pool Name | Pool name | text | (appears only when configured) | `POOL6` | created by: ipv6 dhcp server POOL6; ipv6 dhcp pool stateless + ipv6 nd other-config-flag |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > DNS | DHCPv6 DNS server | text | (appears only when configured) | `2001:DB8::53` | created by: ipv6 dhcp server POOL6; ipv6 dhcp pool stateless + ipv6 nd other-config-flag |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Domain Name | Domain name | text | (appears only when configured) | `ccna.com` | created by: ipv6 dhcp server POOL6; ipv6 dhcp pool stateless + ipv6 nd other-config-flag |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegation Pool | prefix delegation pool | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ipv6 dhcp server POOL6; ipv6 dhcp pool stateless + ipv6 nd other-config-flag |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegations > <prefix> > DUID | **Template row** (graded 2026-12-22): DUID in a static prefix-delegation | text | (appears only when configured) | `0003000100D0BC123456` | prefix-delegation <prefix>/<len> <DUID> |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegations > <prefix> > Static Preferred Lifetime | **Template row** (graded 2026-12-22): first number after `lifetime` | number | (appears only when configured) | `3600` = lifetime 3600 1800; `604800` when not typed | prefix-delegation … lifetime 3600 1800 |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegations > <prefix> > Static Valid Lifetime | **Template row** (graded 2026-12-22): second number after `lifetime` | number | (appears only when configured) | `1800` = lifetime 3600 1800; `2592000` when not typed | prefix-delegation … lifetime 3600 1800 |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegation Pool > <local pool> > Name | **Template row** (graded 2026-12-22): local pool used for delegation | text | (appears only when configured) | `LP`. Case-sensitive | prefix-delegation pool LP |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegation Pool > <local pool> > Dynamic Valid Lifetime | **Template row** (graded 2026-12-22): first number after `lifetime` | number | (appears only when configured) | `7200` = lifetime 7200 3600; `2592000` when not typed | prefix-delegation pool LP lifetime 7200 3600 |
| DHCPv6 > DHCPv6 Pools > <DHCPv6 pool> > Prefix Delegation Pool > <local pool> > Dynamic Preferred Lifetime | **Template row** (graded 2026-12-22): second number after `lifetime` | number | (appears only when configured) | `3600` = lifetime 7200 3600; `604800` when not typed | prefix-delegation pool LP lifetime 7200 3600 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Local Pool Name | Local pool name | text | (appears only when configured) | `LP6` | created by: ipv6 local pool LP6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Prefix | IPv6 prefix length / prefix | text | (appears only when configured) | `2001:DB8:200::` | created by: ipv6 local pool LP6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Prefix Length | Prefix length | number / code | (appears only when configured) | `48` = ipv6 local pool LP6 | created by: ipv6 local pool LP6 |
| DHCPv6 > Local Pools > <IPv6 local pool> > Sub Prefix Length | Sub-prefix length | number / code | (appears only when configured) | `64` = ipv6 local pool LP6 | created by: ipv6 local pool LP6 |

## SNMP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| SNMP > SNMP Communities | List of SNMP community (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| SNMP > Trap Receivers | SNMP trap receivers | text / list (empty by default) | `(empty)` |  |  |
| SNMP > SNMP Communities > <SNMP community> | One entry per SNMP community; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = snmp-server community public ro / snmp-server community C0 ro; `1` = snmp-server community private rw / snmp-server community C1 rw | created by: snmp-server community public ro; snmp-server community private rw |

## TCP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| TCP > Service Nagle | service nagle (1 on) | 0/1 flag | `0` | `0` = default; `1` = service nagle | service nagle |
| TCP > TCP MSS | ip tcp mss | 0/1 flag | `0` |  |  |

## Firewall

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Firewall > IP Inspect Names | List of CBAC inspect rule set (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Firewall > Global Alert | CBAC alerts (1 on, 0 = ip inspect alert-off) | 0/1 flag | `1` | `0` = ip inspect alert-off / audit-trail; `1` = default | ip inspect alert-off / audit-trail |
| Firewall > Global Audit Trail | ip inspect audit-trail (-1 default/off, 1 on) | number / code | `-1` | `1` = ip inspect alert-off / audit-trail; `-1` = default | ip inspect alert-off / audit-trail |
| Firewall > DNS Timeout | ip inspect dns-timeout, ms | number / code | `5000` | `5000` = default; `7000` = ip inspect timers | ip inspect timers |
| Firewall > FIN-WAIT Time | ip inspect tcp finwait-time, ms | number / code | `5000` | `5000` = default; `7000` = ip inspect timers | ip inspect timers |
| Firewall > SYN-WAIT Time | ip inspect tcp synwait-time, ms | number / code | `30000` | `20000` = ip inspect timers; `30000` = default | ip inspect timers |
| Firewall > UDP Idle Time | ip inspect udp idle-time, ms | number / code | `30000` | `30000` = default; `40000` = ip inspect timers | ip inspect timers |
| Firewall > TCP Idle Time | ip inspect tcp idle-time, ms | number / code | `3600000` | `1800000` = ip inspect timers; `3600000` = default | ip inspect timers |
| Firewall > MAX Incomplete High | ip inspect max-incomplete high | number / code | `4294967295` | `600` = ip inspect max-incomplete / one-minute; `4294967295` = default | ip inspect max-incomplete / one-minute |
| Firewall > MAX Incomplete Low | ip inspect max-incomplete low | number / code | `4294967295` | `400` = ip inspect max-incomplete / one-minute; `4294967295` = default | ip inspect max-incomplete / one-minute |
| Firewall > TCP MAX Incomplete Host | ip inspect tcp max-incomplete host | number / code | `4294967295` | `50` = ip inspect max-incomplete / one-minute; `4294967295` = default | ip inspect max-incomplete / one-minute |
| Firewall > TCP MAX Incomplete Host Blocktime | block-time, minutes | number / code | `0` | `0` = default; `120000` = ip inspect max-incomplete / one-minute | ip inspect max-incomplete / one-minute |
| Firewall > One Minute High | ip inspect one-minute high | number / code | `4294967295` | `600` = ip inspect max-incomplete / one-minute; `4294967295` = default | ip inspect max-incomplete / one-minute |
| Firewall > One Minute Low | ip inspect one-minute low | number / code | `4294967295` | `400` = ip inspect max-incomplete / one-minute; `4294967295` = default | ip inspect max-incomplete / one-minute |
| Firewall > IP Inspect Names > <CBAC inspect rule set> > Name | Name | text | (appears only when configured) | `FW`, `FW2` | created by: ip inspect FW in / out; ip inspect name FW settings |
| Firewall > IP Inspect Names > <CBAC inspect rule set> > Protocols > <inspected protocol> > Protocol name | Inspected protocol | text | (appears only when configured) | `tcp`, `udp`, `icmp` … | created by: ip inspect FW in / out; ip inspect name FW settings |
| Firewall > IP Inspect Names > <CBAC inspect rule set> > Protocols > <inspected protocol> > Alert | Alert setting (-1 default, 1 on, 0 off) | number / code | (appears only when configured) | `0` = alert off / ip inspect name IN1 tcp alert off; `1` = alert on / ip inspect name IN0 tcp alert on; `-1` = not set (default) / ip inspect name FW settings | (see codes) |
| Firewall > IP Inspect Names > <CBAC inspect rule set> > Protocols > <inspected protocol> > Audit trail | Audit-trail setting (-1 default, 1 on, 0 off) | number / code | (appears only when configured) | `0` = audit-trail off / ip inspect name IN3 tcp audit-trail off; `1` = audit-trail on / ip inspect name IN2 tcp audit-trail on; `-1` = not set (default) / ip inspect name FW settings | (see codes) |
| Firewall > IP Inspect Names > <CBAC inspect rule set> > Protocols > <inspected protocol> > Timeout | Timeout, seconds | number / code | (appears only when configured) | `99` = ip inspect name IN4 tcp timeout 99; `3600` = ip inspect name FW settings / ip inspect name IN0 tcp alert on | created by: ip inspect FW in / out; ip inspect name FW settings |

## IPS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| IPS > Ips List | List of IPS rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IPS > Signature Categories | List of IPS signature category (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| IPS > Signature | IPS signature settings | text / list (empty by default) | `(empty)` |  |  |
| IPS > Notify Log | ip ips notify log (1 on) | 0/1 flag | `1` | `0` = no ip ips notify log; `1` = default | no ip ips notify log |
| IPS > Config Location | ip ips config location | text | `(empty)` | `flash:ipsdir` | ip ips config location / notify |
| IPS > Config Location Retries | config location retries | number / code | `1` | `1` = default; `3` = ip ips config location / notify | ip ips config location / notify |
| IPS > Ips List > <IPS rule> > IPS Name | IPS rule name | text | (appears only when configured) | `IPS1` | created by: ip ips IPS1 in / out |
| IPS > Ips List > <IPS rule> > IPS ACL | IPS rule ACL | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ip ips IPS1 in / out |
| IPS > Signature Categories > <IPS signature category> > NAME | Category name | text | (appears only when configured) | `all`, `iosipsbasic` | created by: ip ips config location / notify; ips category all retired true |
| IPS > Signature Categories > <IPS signature category> > Retired | Signature category retired state | number / code | (appears only when configured) | `1` = retired false (enabled) / ip ips config location / notify; `2` = retired true / ip ips config location / notify | ips category all retired false |
| IPS > Signature > Enabled | Enabled (1) / disabled (0) | 0/1 flag | (appears only when configured) | `0` | created by: ip ips IPS1 in / out |
| IPS > Signature > Retired | Signature category retired state | number / code | (appears only when configured) | `1` = retired false (enabled); `2` = retired true | (see codes) |
| IPS > Signature > Icmp Signature Id | Signature ID | number / code | (appears only when configured) | `2004` | created by: ip ips IPS1 in / out |
| IPS > Signature > Icmp Sub Id | Signature sub-ID | 0/1 flag | (appears only when configured) | `0` | created by: ip ips IPS1 in / out |

## Parser View

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Parser View > Views | List of parser view (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## Command Privilege

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Command Privilege > Commands | List of privilege command (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Command Privilege > Commands > <privilege command> | One entry per privilege command; the value is the entry's text | text | (appears only when configured) | `privilege exec level 5 show running-config` | created by: privilege exec level 5 show running-config |

## Zone based firewall

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Zone based firewall > Zone Names | List of security zone (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Zone based firewall > Zone Pairs | List of zone pair (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Zone based firewall > Zone Names > <security zone> | One entry per security zone; the value is the entry's text | text | (appears only when configured) | `IN-ZONE`, `OUT-ZONE` | created by: zone security IN / OUT + zone-pair |
| Zone based firewall > Zone Pairs > <zone pair> > Name | Name | text | (appears only when configured) | `IN-TO-OUT` | created by: zone security IN / OUT + zone-pair |
| Zone based firewall > Zone Pairs > <zone pair> > Source Zone | Zone-pair source zone | text | (appears only when configured) | `IN-ZONE` | created by: zone security IN / OUT + zone-pair |
| Zone based firewall > Zone Pairs > <zone pair> > Destination Zone | Zone-pair destination zone | text | (appears only when configured) | `OUT-ZONE` | created by: zone security IN / OUT + zone-pair |
| Zone based firewall > Zone Pairs > <zone pair> > Service Policy | Zone-pair inspect policy | text | (appears only when configured) | `IN-TO-OUT` | created by: zone security IN / OUT + zone-pair |

## Custom Queues

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List | List of queue protocol rule (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Custom Queues > Custom Queue Info List > <custom queue list> > Queues Infos > <queue> | One entry per queue; the value is the entry's text | text | `(empty)` | `(empty)`, `queue-list 1 queue 1 byte-count 3000` | queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Default Queue | queue-list default queue | text | `(empty)` | `queue-list 1 default 2`, `(empty)` | queue-list 1 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > IP | Rule matches IP (1) | 0/1 flag | (appears only when configured) | `1` = queue-list 1 / queue-list 3 protocol ip 2 tcp 23 | created by: queue-list 1; queue-list 3 protocol ip 2 tcp 23 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > IPv6 | Rule matches IPv6 (1) | 0/1 flag | (appears only when configured) | `0` = queue-list 1 / queue-list 3 protocol ip 2 tcp 23 | created by: queue-list 1; queue-list 3 protocol ip 2 tcp 23 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > Keyword | Keyword code | number / code | (appears only when configured) | `0` = list (ACL) / queue-list 3 protocol ip 2 list 101; `1` = tcp port / queue-list 1; `2` = udp port / queue-list 3 protocol ip 2 udp 53 | queue-list 3 protocol ip 2 udp 53; queue-list 3 protocol ip 2 list 101 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > Key Value | Port value | number / code | (appears only when configured) | `23` = queue-list 3 protocol ip 2 tcp 23; `53` = queue-list 3 protocol ip 2 udp 53; `80` = queue-list 1; `101` = queue-list 3 protocol ip 2 list 101 | queue-list 3 protocol ip 2 udp 53; queue-list 3 protocol ip 2 list 101 |
| Custom Queues > Custom Queue Info List > <custom queue list> > Protocol List > <queue protocol rule> > Queue Index | Queue number | number / code | (appears only when configured) | `1` = queue-list 1; `2` = queue-list 3 protocol ip 2 tcp 23 | created by: queue-list 1; queue-list 3 protocol ip 2 tcp 23 |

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
| Policy Maps > Policy Map List > <policy map> > <class> > Class Map | Class used in the policy | text | (appears only when configured) | `IN-PROTOCOLS` | created by: zone security IN / OUT + zone-pair; policy-map type inspect PMI + class (inspect) |
| Policy Maps > Policy Map List > <policy map> > <class> > Action | Action for the class | number / code | (appears only when configured) | `0` = drop log / no action set / policy-map type inspect PMDL + class (drop log); `1` = drop / policy-map type inspect PMD + class (drop); `2` = inspect / zone security IN / OUT + zone-pair; `3` = pass / policy-map type inspect PMP + class (pass) | (see codes) |
| Policy Maps > Policy Map List > <policy map> > <class> > Map Name | Class name | text | (appears only when configured) | `C-ANY`, `C-ALL`, `class-default` | created by: policy-map QOS (priority / bandwidth / police); policy-map PMQ (plain QoS) |
| Policy Maps > Policy Map List > <policy map> > <class> > Bandwidth | bandwidth (kbps) for the class | number / code | (appears only when configured) | `0` = policy-map QOS (priority / bandwidth / police) / policy-map PMQ (plain QoS); `100` = policy-map PMQ (plain QoS); `200` = policy-map QOS (priority / bandwidth / police) | created by: policy-map QOS (priority / bandwidth / police); policy-map PMQ (plain QoS) |
| Policy Maps > Policy Map List > <policy map> > <class> > Queue Limit | queue-limit | number / code | (appears only when configured) | `64` = policy-map QOS (priority / bandwidth / police) / policy-map PMQ (plain QoS) | created by: policy-map QOS (priority / bandwidth / police); policy-map PMQ (plain QoS) |
| Policy Maps > Policy Map List > <policy map> > <class> > Priority | priority (kbps) / HSRP priority | number / code | (appears only when configured) | `0` = policy-map QOS (priority / bandwidth / police) / policy-map PMQ (plain QoS); `100` = policy-map QOS (priority / bandwidth / police) | created by: policy-map QOS (priority / bandwidth / police); policy-map PMQ (plain QoS) |

## Parameter Maps

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Parameter Maps > Parameter Map List | List of parameter map (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Parameter Maps > Parameter Map List > <parameter map> > Parameter Map Name | Parameter map name | text | (appears only when configured) | `PM` | created by: parameter-map type inspect PM; parameter-map type inspect PAR0 |
| Parameter Maps > Parameter Map List > <parameter map> > Parameter Map Type | Parameter map type | number / code | (appears only when configured) | `2` = inspect / parameter-map type inspect PM | (see codes) |
| Parameter Maps > Parameter Map List > <parameter map> > Alert | Alert setting (-1 default, 1 on, 0 off) | number / code | (appears only when configured) | `0` = alert off; `1` = alert on / parameter-map type inspect PM; `-1` = not set (default) | (see codes) |
| Parameter Maps > Parameter Map List > <parameter map> > Audit-Trail | audit-trail (1 on) | 0/1 flag | (appears only when configured) | `1` = parameter-map type inspect PM | created by: parameter-map type inspect PM |

## Priority Queue

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Priority Queue > Priority Lists | List of priority list (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Priority Queue > Priority Lists > <priority list> > Protocol | priority-list protocol rule | text | (appears only when configured) | ` protocol ip high tcp 23` | created by: priority-list 1; priority-list 2 protocol ip high |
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
| IKE > Crypto Transform Sets > <IPsec transform set> > AH Transform | AH transform code | number / code | (appears only when configured) | `0` = none / crypto ipsec transform-set TS esp-aes esp-sha-hmac; `1` = ah-md5-hmac / transform-set AH0 ah-md5-hmac esp-aes; `2` = ah-sha-hmac / transform-set AH1 ah-sha-hmac esp-aes | (see codes) |
| IKE > Crypto Transform Sets > <IPsec transform set> > ESP Authentication Transform | ESP authentication transform | number / code | (appears only when configured) | `0` = none / transform-set AH0 ah-md5-hmac esp-aes; `1` = esp-md5-hmac / crypto ipsec transform-set TS2 esp-3des esp-md5-hmac; `2` = esp-sha-hmac / crypto ipsec transform-set TS esp-aes esp-sha-hmac | (see codes) |
| IKE > Crypto Transform Sets > <IPsec transform set> > ESP Encryption Transform | ESP encryption transform | number / code | (appears only when configured) | `0` = none / transform-set AHONLY ah-sha-hmac (no esp); `1` = esp-aes when no esp auth transform follows / transform-set AH0 ah-md5-hmac esp-aes; `2` = esp-aes 192 / transform-set ENC3 esp-aes 192 esp-sha-hmac; `3` = esp-aes 256 / transform-set ENC4 esp-aes 256 esp-sha-hmac; `4` = esp-aes (with esp-sha/md5-hmac) / crypto ipsec transform-set TS esp-aes esp-sha-hmac; `5` = esp-des / transform-set ENC0 esp-des esp-sha-hmac; `6` = esp-3des / crypto ipsec transform-set TS2 esp-3des esp-md5-hmac | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Name | Name | text | (appears only when configured) | `CMAP` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Respond | crypto map respond flag | 0/1 flag | (appears only when configured) | `0` = crypto map CMAP 10 ipsec-isakmp | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Number | Policy / sequence number | number / code | (appears only when configured) | `10` = crypto map CMAP 10 ipsec-isakmp | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Peers > <crypto peer> > Address | Address | IPv4 address | (appears only when configured) | `203.0.113.2` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > Name | Name | text | (appears only when configured) | `TS` | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > AH Transform | AH transform code | number / code | (appears only when configured) | `0` = none / crypto map CMAP 10 ipsec-isakmp; `1` = ah-md5-hmac; `2` = ah-sha-hmac | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > ESP Authentication Transform | ESP authentication transform | number / code | (appears only when configured) | `0` = none; `1` = esp-md5-hmac; `2` = esp-sha-hmac / crypto map CMAP 10 ipsec-isakmp | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Transform Set > <transform set> > ESP Encryption Transform | ESP encryption transform | number / code | (appears only when configured) | `0` = none; `1` = esp-aes when no esp auth transform follows; `2` = esp-aes 192; `3` = esp-aes 256; `4` = esp-aes (with esp-sha/md5-hmac) / crypto map CMAP 10 ipsec-isakmp; `5` = esp-des; `6` = esp-3des | (see codes) |
| IKE > Crypto Map Sets > <crypto map> > Sequence List > <crypto map entry> > Match address | ACL matched by the crypto map | number / code | (appears only when configured) | `110` = crypto map CMAP 10 ipsec-isakmp | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto Map Sets > <crypto map> > Ports > <port> | One entry per port; the value is the entry's text | text | (appears only when configured) | `GigabitEthernet0/0/0` | created by: crypto map on interface |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Name | Name | text | (appears only when configured) | `DMAP` | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Sequence number | Sequence number | number / code | (appears only when configured) | `10` = crypto dynamic-map DMAP 10 | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > Name | Name | text | (appears only when configured) | `TS` | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > AH Transform | AH transform code | number / code | (appears only when configured) | `0` = none / crypto dynamic-map DMAP 10; `1` = ah-md5-hmac; `2` = ah-sha-hmac | (see codes) |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > ESP Authentication Transform | ESP authentication transform | number / code | (appears only when configured) | `0` = none; `1` = esp-md5-hmac; `2` = esp-sha-hmac / crypto dynamic-map DMAP 10 | (see codes) |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Crypto Transform Sets > <IPsec transform set> > ESP Encryption Transform | ESP encryption transform | number / code | (appears only when configured) | `0` = none; `1` = esp-aes when no esp auth transform follows; `2` = esp-aes 192; `3` = esp-aes 256; `4` = esp-aes (with esp-sha/md5-hmac) / crypto dynamic-map DMAP 10; `5` = esp-des; `6` = esp-3des | (see codes) |
| IKE > Crypto Dynamic Maps > <dynamic crypto map> > Reverse-route | reverse-route (1 on) | 0/1 flag | (appears only when configured) | `0` = crypto dynamic-map DMAP 10 | created by: crypto dynamic-map DMAP 10 |
| IKE > Crypto Map Sets > <crypto map> > Ports | Interfaces this applies to | text / list (empty by default) | (appears only when configured) |  | created by: crypto map CMAP 10 ipsec-isakmp |
| IKE > Crypto ISAKMP Policy > 20 > Number | Policy / sequence number | number / code | (appears only when configured) | `20` = crypto isakmp policy 20 defaults only | created by: crypto isakmp policy 20 defaults only |
| IKE > Crypto ISAKMP Policy > 20 > Authentication type | ISAKMP authentication | text / list (empty by default) | (appears only when configured) |  | created by: crypto isakmp policy 20 defaults only |
| IKE > Crypto ISAKMP Policy > 20 > Hash algorithm | ISAKMP hash | text / list (empty by default) | (appears only when configured) |  | created by: crypto isakmp policy 20 defaults only |
| IKE > Crypto ISAKMP Policy > 20 > Encryption | ISAKMP encryption | text / list (empty by default) | (appears only when configured) |  | created by: crypto isakmp policy 20 defaults only |
| IKE > Crypto ISAKMP Policy > 20 > Group | Diffie-Hellman group | 0/1 flag | (appears only when configured) | `1` = crypto isakmp policy 20 defaults only | created by: crypto isakmp policy 20 defaults only |
| IKE > Crypto ISAKMP Policy > 20 > Lifetime | SA lifetime, seconds | number / code | (appears only when configured) | `86400` = crypto isakmp policy 20 defaults only | created by: crypto isakmp policy 20 defaults only |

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
| GRE > Interface Tunnels > <tunnel interface> > Port number | Tunnel port number | number / code | (appears only when configured) | `4` = interface tunnel 0 (GRE) | created by: interface tunnel 0 (GRE) |
| GRE > Interface Tunnels > <tunnel interface> > Source | Tunnel source interface/address | text | (appears only when configured) | `GigabitEthernet0/0/0` | created by: interface tunnel 0 (GRE) |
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
| Call Manager Express > Dial Peers > <dial peer> > Tag Number | Tag number | 0/1 flag | (appears only when configured) | `1` = dial-peer voice 1 voip | created by: dial-peer voice 1 voip |
| Call Manager Express > Dial Peers > <dial peer> > Destination Pattern | destination-pattern | text | (appears only when configured) | `2...` | created by: dial-peer voice 1 voip |
| Call Manager Express > Dial Peers > <dial peer> > Session Target | session target | IPv4 address | (appears only when configured) | `10.2.2.1` | created by: dial-peer voice 1 voip |
| Call Manager Express > Telephony Service > Auto Assign Commands | Auto-assigned commands | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > Telephony Service > Maximum Directory Number | max-dn | number / code | (appears only when configured) | `5` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > Telephony Service > Maximum EPhone Number | max-ephones | number / code | (appears only when configured) | `5` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > Telephony Service > Source IP | CME source address | IPv4 address | (appears only when configured) | `10.1.1.1` | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > Telephony Service > Source Port | CME source port | number / code | (appears only when configured) | `2000` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhones > <IP phone> > Tag Number | Tag number | 0/1 flag | (appears only when configured) | `1` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhones > <IP phone> > MAC Address | MAC address in use (mac-address overrides the BIA) | MAC address | (appears only when configured) | `0001.4321.1234` | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhones > <IP phone> > Buttons > 1 > Button | Phone button | 0/1 flag | (appears only when configured) | `1` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhones > <IP phone> > Buttons > 1 > 1 > Directory Number | Directory number | 0/1 flag | (appears only when configured) | `1` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhones > <IP phone> > Buttons > 1 > 1 > Directory Line Number | Directory line number | number / code | (appears only when configured) | `1001` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhone Directories > <directory entry> > Directory Number | Directory number | 0/1 flag | (appears only when configured) | `1` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |
| Call Manager Express > EPhone Directories > <directory entry> > Directory Line Number | Directory line number | number / code | (appears only when configured) | `1001` = telephony-service / ephone-dn / ephone | created by: telephony-service / ephone-dn / ephone |

## Hsrp

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Hsrp | HSRP global settings | text / list (empty by default) | `(empty)` |  |  |
| Hsrp > 1 > Priority  | HSRP priority | number / code | (appears only when configured) | `110` = standby 1 priority 110 / preempt (side effect) | standby 1 priority 110 / preempt |
| Hsrp > 1 > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off; `1` = standby N preempt / standby 1 priority 110 / preempt (side effect) | (see codes) |
| Hsrp > 5 > Priority  | HSRP priority | number / code | (appears only when configured) | `150` = standby 5 priority 150 (side effect) | standby 5 priority 150 |
| Hsrp > 5 > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off / no standby 5 preempt (side effect); `1` = standby N preempt / standby 5 preempt (side effect) | (see codes) |

## Hsrpv6

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Hsrpv6 | HSRPv6 global settings | text / list (empty by default) | `(empty)` |  |  |
| Hsrpv6 > 2 > Priority  | HSRP priority | number / code | (appears only when configured) | `100` | created by: standby 2 ipv6 autoconfig |
| Hsrpv6 > 2 > Preempt  | HSRP preempt (1 on) | 0/1 flag | (appears only when configured) | `0` = off; `1` = standby N preempt | (see codes) |

## BBA Groups

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| BBA Groups | List of BBA group (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| BBA Groups > <BBA group> > Group Name | BBA group name | text | (appears only when configured) | `global` | created by: bba-group pppoe GLOBAL |
| BBA Groups > <BBA group> > Virtual Template | BBA group virtual-template | 0/1 flag | (appears only when configured) | `1` = bba-group pppoe GLOBAL | created by: bba-group pppoe GLOBAL |
| BBA Groups > <BBA group> > Protocol PPPOE | PPPoE protocol | 0/1 flag | (appears only when configured) | `1` = bba-group pppoe GLOBAL | created by: bba-group pppoe GLOBAL |

## TTY

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| TTY | TTY line settings | text / list (empty by default) | `(empty)` |  |  |

## VLANS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| VLANS > <VLAN> > VLAN Name | VLAN name | text | `default`, `fddi-default`, `token-ring-default` … |  |  |

## Dot11 Configuration

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Dot11 Configuration > SSID Configurations | List of SSID (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Dot11 Configuration > SSID Configurations > <SSID> > SSID name | **Template row** (graded 2026-12-22): SSID | text | (appears only when configured) | `OFFICE`. Case-sensitive | dot11 ssid OFFICE |
| Dot11 Configuration > SSID Configurations > <SSID> > Authentication > WPA key management | **Template row** (graded 2026-12-22): WPA key management | 0/1 flag | (appears only when configured) | `1` = on | authentication key-management wpa |
| Dot11 Configuration > SSID Configurations > <SSID> > Authentication > Open Authentication | **Template row** (graded 2026-12-22): open authentication | text | (appears only when configured) | `open`; empty with an EAP list | authentication open |
| Dot11 Configuration > SSID Configurations > <SSID> > Authentication > EAP method | **Template row** (graded 2026-12-22): EAP method | text | (appears only when configured) | `open eap` or `network-eap` | authentication open eap <list> / network-eap <list> |
| Dot11 Configuration > SSID Configurations > <SSID> > Authentication > Open eap | **Template row** (graded 2026-12-22): EAP list name, for either method | text | (appears only when configured) | `EAPLIST` | authentication open eap EAPLIST |
| Dot11 Configuration > SSID Configurations > <SSID> > Wpa-psk > Key entered as | **Template row** (graded 2026-12-22): key format | text | (appears only when configured) | `ascii` | wpa-psk ascii 0 <key> |
| Dot11 Configuration > SSID Configurations > <SSID> > Wpa-psk > Unencrypted | **Template row** (graded 2026-12-22): key typed unencrypted | 0/1 flag | (appears only when configured) | `1` = `0` before the key | wpa-psk ascii 0 <key> |
| Dot11 Configuration > SSID Configurations > <SSID> > Wpa-psk > Key | **Template row** (graded 2026-12-22): the key, in plain text; stays empty unless WPA key management is on | text | (appears only when configured) | as typed | wpa-psk ascii 0 <key> |
| Dot11 Configuration > SSID Configurations > <SSID> > Guest mode | **Template row** (graded 2026-12-22): SSID broadcast in beacons | 0/1 flag | (appears only when configured) | `1` = on | guest-mode |
| Dot11 Configuration > Dot11Radio Configurations | Wireless radio settings (none on this model) | text / list (empty by default) | `(empty)` |  |  |

## STP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| STP > VLAN | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| STP > RSTP | Spanning-tree mode | 0/1 flag | `0` | `0` = pvst; `1` = rapid-pvst (C9200L default); mst is rejected | (see codes) |
| STP > PortFast Default | spanning-tree portfast default (1 on) | 0/1 flag | `0` |  |  |
| STP > BPDU Guard Default | spanning-tree portfast bpduguard default (1 on) | 0/1 flag | `0` |  |  |
| STP > Loopguard Default | spanning-tree loopguard default (1 on) | 0/1 flag | `0` |  |  |
| STP > Port Costs | List of port (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## Key Chains

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Key Chains | List of key chain (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Key Chains > <key chain> > Key Name > Key ID > Key-String | Key string | text | (appears only when configured) | `secret` | key chain KC2 key 1 |
| Key Chains > <key chain> > Key Name > Key ID > Cryptographic Algorithm | Key chain algorithm | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: ip ospf authentication key-chain KC |

## Commands that changed no gradable item

Either PT rejected the command (not in the running-config), or it was accepted but no assessment item records it.

| Command tested | Accepted into running-config? |
|---|---|
| ip address secondary 10.2.2.1/24 | no (rejected or already set) |
| speed 10 | yes |
| speed 100 | yes |
| speed 1000 | yes |
| speed auto | no (rejected or already set) |
| keepalive 20 | no (rejected or already set) |
| no keepalive | no (rejected or already set) |
| keepalive (back) | no (rejected or already set) |
| ip virtual-reassembly | no (rejected or already set) |
| ip unnumbered (IF2 borrows IF) | no (rejected or already set) |
| ipv6 unnumbered | no (rejected or already set) |
| standby version 2 | yes |
| standby 1 authentication md5 key-string cisco | no (rejected or already set) |
| standby 1 timers 2 7 | yes |
| standby 1 track g0/0/1 30 (or similar) | no (rejected or already set) |
| logging on | no (rejected or already set) |
| vty exec-timeout 10 0 | no (rejected or already set) |
| no ip ftp passive | no (rejected or already set) |
| mac address-table static | no (rejected or already set) |
| config-register 0x2142 | no (rejected or already set) |
| ipv6 host www6 2001:db8::5 | no (rejected or already set) |
| crypto key generate rsa modulus 1024 | no (rejected or already set) |
| crypto key generate rsa modulus 2048 | no (rejected or already set) |
| ip ssh version 2 | no (rejected or already set) |
| snmp-server host 10.9.9.9 public | no (rejected or already set) |
| parser view SHOWONLY | no (rejected or already set) |
| no ip cef | no (rejected or already set) |
| no ip forward-protocol udp tftp | yes |
| ipv6 unicast-routing | no (rejected or already set) |
| no ip dhcp relay information option (relay off?) | no (rejected or already set) |
| ip dhcp subscriber-id | no (rejected or already set) |
| ip dhcp snooping | no (rejected or already set) |
| ip dhcp snooping vlan 1 | no (rejected or already set) |
| no ip dhcp snooping verify mac-address | no (rejected or already set) |
| no ip dhcp snooping information option | no (rejected or already set) |
| ip dhcp snooping information option allow-untrusted | no (rejected or already set) |
| ip arp inspection vlan 1 | no (rejected or already set) |
| ip arp inspection validate src-mac | no (rejected or already set) |
| ip arp inspection validate dst-mac | no (rejected or already set) |
| ip arp inspection validate ip | no (rejected or already set) |
| ip arp inspection validate ip allow zeros | no (rejected or already set) |
| ip arp inspection validate src-mac dst-mac ip | no (rejected or already set) |
| ip nat pool P2 (prefix-length) | no (rejected or already set) |
| ospf default-information originate always | no (rejected or already set) |
| ospf log-adjacency-changes | no (rejected or already set) |
| eigrp metric weights / maximum-paths | no (rejected or already set) |
| ipv6 router rip RIPNG | no (rejected or already set) |
| bgp log-neighbor-changes | no (rejected or already set) |
| bgp no synchronization | no (rejected or already set) |
| bgp distance 20 200 200 | no (rejected or already set) |
| isakmp hash sha256 | no (rejected or already set) |
| isakmp authentication rsa-sig | no (rejected or already set) |
| isakmp authentication pre-share | no (rejected or already set) |
| isakmp group 14 | no (rejected or already set) |
| crypto isakmp key + ipv6 address | no (rejected or already set) |
| ip flow monitor on interface | yes |
| ephone directory entry | no (rejected or already set) |
| dot1x pae supplicant (router port) | no (rejected or already set) |
| vtp mode transparent | no (rejected or already set) |
| vtp domain CCNA / password / version 2 | no (rejected or already set) |
| ip tcp mss 1400? (ip tcp adjust) | no (rejected or already set) |
| ip tcp synwait-time 10 | no (rejected or already set) |
| transform-set ENC5 esp-seal esp-sha-hmac | no (rejected or already set) |
| transform-set ENC6 esp-null esp-sha-hmac | no (rejected or already set) |
| transform-set ENC7 esp-gcm esp-sha-hmac | no (rejected or already set) |
| transform-set ENC8 esp-gmac esp-sha-hmac | no (rejected or already set) |
| transform-set AUT2 esp-aes esp-sha256-hmac | no (rejected or already set) |
| transform-set AUT3 esp-aes esp-sha384-hmac | no (rejected or already set) |
| transform-set AUT4 esp-aes esp-sha512-hmac | no (rejected or already set) |
| transform-set AH2 ah-sha256-hmac esp-aes | no (rejected or already set) |
| parameter-map type urlfpolicy local PAR2 | no (rejected or already set) |
| parameter-map type regex PAR3 | no (rejected or already set) |
| area 15 nssa default-information-originate | no (rejected or already set) |
| snmp-server community C2 ro 5 | no (rejected or already set) |
| snmp-server community C3 rw 5 | no (rejected or already set) |
| ips signature 2004 0 enable | no (rejected or already set) |
| queue-list 3 protocol ip 2 fragments | no (rejected or already set) |
| queue-list 3 protocol ip 2 lt 100 | no (rejected or already set) |
| queue-list 3 protocol ip 2 gt 1000 | no (rejected or already set) |
| write memory | no (rejected or already set) |
| snmp-server host v2c | no (rejected or already set) |
| snmp-server host traps | no (rejected or already set) |
| snmp-server host (plain) | no (rejected or already set) |
| snmp-server enable traps | no (rejected or already set) |
| snmp-server location / contact | yes |
| config-register 0x2142 | no (rejected or already set) |
| config-register 0x2102 | no (rejected or already set) |
| keepalive 15 on port | no (rejected or already set) |
| no keepalive on port | no (rejected or already set) |
| ip tcp mss? (global) | no (rejected or already set) |
| ip tcp adjust-mss on port | no (rejected or already set) |
| crypto key generate rsa 1024 | no (rejected or already set) |
| parser view superview | no (rejected or already set) |
| g0/0/1 no shutdown (parent) | no (rejected or already set) |
| no interface .20 | no (rejected or already set) |
| ipv6 nd managed-config-flag | yes |
| ipv6 address autoconfig default | no (rejected or already set) |
