# 2960-24TT: every gradable item (Packet Tracer 9.2)

273 distinct gradable items after configuring every feature the experiments cover (1706 raw items on a new device, 2153 after configuration).

Repeated entries are collapsed: `<port>` is any interface, `<line>` any VTY line, and `<...>` one entry of a list (an ACL, a pool, a process). **Values** lists each code and the command that produced it; `default` = value on a new device.

| Status | Items |
|---|---|
| not changed by any tested command | 83 |
| appeared when configured | 77 |
| changed by a tested command | 108 |
| changed as side effect | 5 |

The device's running-config and startup-config are also gradable: `IOS Configuration > Running Configuration > LINES > <line>` holds each config line, and `Entire Config` holds the whole config as text chunks.

## Device Model

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Device Model | Hardware model of the device | text | `2960-24TT` |  |  |

## Custom Model Name

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Model Name | Custom model name set for the device | text / list (empty by default) | `(empty)` |  |  |

## Device Type

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Device Type | Device category code (0 router, 1 switch, 16 multilayer switch, ...) | 0/1 flag | `1` |  |  |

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
| Ports > <port> > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | 0/1 flag | `1`, `0` | `0` = default; `1` = interface vlan 10 SVI / interface vlan 1 management | interface vlan 1 management |
| Ports > <port> > Port Type | Port media code: 5 or 6 = fiber (see the reference's Port Type codes) | number / code | `3`, `4`, `17` | `2` = copper Ethernet (10 Mb); `3` = copper FastEthernet / default; `4` = copper GigabitEthernet / default; `5` = FIBER FastEthernet; `6` = FIBER GigabitEthernet; `7` = serial; `16` = port-channel (EtherChannel); `17` = VLAN interface / interface vlan 10 SVI; `25` = tunnel; `29` = Virtual-Access | (see codes) |
| Ports > <port> > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | number / code | `14400000` | `14400000` = interface vlan 10 SVI / default | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Bandwidth Auto Negotiate | Speed setting: autoNegotiate=true/false and bandwidth in kbps (speed / bandwidth) | key=value text | `autoNegotiate=true bandwidth=100000`, `autoNegotiate=true bandwidth=1000000` |  |  |
| Ports > <port> > Duplex Auto Negotiate | Duplex setting: autoNegotiate=true/false and isFullDuplex=true/false (duplex) | key=value text | `autoNegotiate=true isFullDuplex=false` |  |  |
| Ports > <port> > BIA | Burned-in MAC address | MAC address | `0050.0FA2.4901`, `0050.0FA2.4902`, `0050.0FA2.4903` … |  |  |
| Ports > <port> > MAC Address | MAC address in use (mac-address overrides the BIA) | MAC address | `0050.0FA2.4901`, `0050.0FA2.4902`, `0050.0FA2.4903` … |  |  |
| Ports > <port> > Description | Interface description | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Link to  | Device/port this port is cabled to | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Link to <device> > Cable Fault | **Template row** (seen on a live link 2026-12-22; graded on the PT8200, C9200L and PC): the cable's authored fault, on both ends of the cable; appears only while a cable is connected | text | `None` | `None`, `CopperOpen`, `FiberBreak`, `TwoPair`, `OverLengthCopper` (also accepted: `CopperShort`, `SplitPair`, `FiberOverLength`, `FiberDirtyConnector`). Exact, case-sensitive match; a missing cable is Incorrect | no command; the student deletes the cable and draws a new one |
| Ports > <port> > Tx Ring Limit | tx-ring-limit value | number / code | `10` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > LLDP Transmit | LLDP transmit on this port (1 on, 0 = no lldp transmit) | 0/1 flag | `1` | `1` = interface vlan 10 SVI / default | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > LLDP Receive | LLDP receive on this port (1 on, 0 = no lldp receive) | 0/1 flag | `1` | `1` = interface vlan 10 SVI / default | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Port Up | Line protocol up (1) or down (0) | 0/1 flag | `0` | `0` = default; `1` = interface vlan 10 SVI / interface vlan 1 management | interface vlan 1 management |
| Ports > <port> > Port Mode | Switchport mode (administrative) | 0/1 flag | `1` | `0` = trunk (switchport mode trunk) / switchport mode trunk; `1` = access / not trunk (default) / default | switchport mode trunk; interface port-channel 1 switchport mode trunk |
| Ports > <port> > Storm Control | storm-control level, percent (100 = off) | number / code | `100` | `50` = storm-control broadcast level 50; `100` = default | storm-control broadcast level 50 |
| Ports > <port> > Bpdufilter | spanning-tree bpdufilter on the port | 0/1 flag | `0` | `0` = spanning-tree bpdufilter disable / default; `1` = spanning-tree bpdufilter enable | spanning-tree bpdufilter enable; spanning-tree bpdufilter disable |
| Ports > <port> > Bpduguard | spanning-tree bpduguard on the port | 0/1 flag | `0` | `0` = spanning-tree bpduguard disable / default; `1` = spanning-tree bpduguard enable | spanning-tree bpduguard enable; spanning-tree bpduguard disable |
| Ports > <port> > Root guard | spanning-tree guard root (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree guard root (side effect) | spanning-tree guard root |
| Ports > <port> > Loop guard | spanning-tree guard loop (1 on) | 0/1 flag | `0` | `0` = default; `1` = spanning-tree guard loop (side effect) | spanning-tree guard loop |
| Ports > <port> > Access VLAN | switchport access vlan | number / code | `1` | `1` = default; `10` = switchport access vlan 10 | switchport access vlan 10 |
| Ports > <port> > Native VLAN | switchport trunk native vlan | number / code | `1` | `1` = default; `99` = switchport trunk native vlan 99 | switchport trunk native vlan 99 |
| Ports > <port> > PortFast | spanning-tree portfast | number / code | `0` | `0` = off / default; `1` = spanning-tree portfast / spanning-tree portfast; `2` = spanning-tree portfast trunk / spanning-tree portfast trunk (on trunk) | spanning-tree portfast; spanning-tree portfast trunk (on trunk) |
| Ports > <port> > L2Nat List | Layer 2 NAT entries | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Trunk VLANs > <allowed VLAN range> | One entry per allowed VLAN range; the value is the entry's text | text | `1-1005` | `10` = switchport trunk allowed vlan 10,20,99; `20` = switchport trunk allowed vlan 10,20,99; `30` = switchport trunk allowed vlan add 30; `99` = switchport trunk allowed vlan 10,20,99 | created by: switchport trunk allowed vlan 10,20,99; switchport trunk allowed vlan add 30 |
| Ports > <port> > CDP Enabled | CDP on (1) / off (0) (cdp enable / cdp run) | 0/1 flag | `1` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Voice Vlan | switchport voice vlan (0 = none) | number / code | `0` | `0` = default; `20` = switchport voice vlan 20 | switchport voice vlan 20 |
| Ports > <port> > Etherchannel Proxy | List of entries (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Ports > <port> > Nonegotiate | switchport nonegotiate (1 on) | 0/1 flag | `0` | `0` = default; `1` = switchport nonegotiate | switchport nonegotiate |
| Ports > <port> > Dynamic Mode | DTP mode | number / code | `1` | `0` = dynamic desirable / switchport mode dynamic desirable; `1` = dynamic auto (C9200L default) / default; `2` = trunk / switchport mode trunk; `3` = access / switchport mode access | switchport mode access; switchport mode trunk; switchport mode dynamic desirable |
| Ports > <port> > Switchport Trunk Encapsulation | Trunk encapsulation | 0/1 flag | `1` | `1` = dot1q (only value PT accepts; isl/negotiate rejected) | (see codes) |
| Ports > <port> > Port Security Proxy | List of entries (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > DHCP Snooping Trust | ip dhcp snooping trust (1 on) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp snooping trust | ip dhcp snooping trust |
| Ports > <port> > DHCP Snooping Limit Rate | ip dhcp snooping limit rate (4294967295 = no limit) | number / code | `4294967295` | `10` = ip dhcp snooping limit rate 10; `4294967295` = default | ip dhcp snooping limit rate 10 |
| Ports > <port> > Dot1x Pae Authenticator | dot1x pae authenticator (1 on) | 0/1 flag | `0` | `0` = default; `1` = dot1x pae authenticator | dot1x pae authenticator |
| Ports > <port> > Auth Port-Control Auto | authentication port-control auto (1 on) | 0/1 flag | `0` | `0` = default; `1` = authentication port-control auto | authentication port-control auto |
| Ports > <port> > Switchport Protected | switchport protected (1 on) | 0/1 flag | `0` | `0` = default; `1` = switchport protected (side effect) | switchport protected |
| Ports > <port> > IP Address | IPv4 / IPv6 address | IPv4 address | `0.0.0.0` | `192.168.1.2`, `10.10.10.1` | interface vlan 1 management |
| Ports > <port> > Subnet Mask | IPv4 subnet mask | IPv4 address | `0.0.0.0` | `255.255.255.0` | interface vlan 1 management |
| Ports > <port> > IPv6 Enable | ipv6 enable on the interface (1 yes) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > Auto Config | ipv6 address autoconfig (1 yes) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > Link Local | IPv6 link-local address | IPv4 address | `0.0.0.0` |  | created by: interface vlan 10 SVI |
| Ports > <port> > Ipv6 Addresses | List of IPv6 address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > Ipv6 Address | List of IPv6 address (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > mtu | Interface MTU (mtu) | number / code | `1500` | `1500` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > ip mtu | IP MTU (ip mtu) | number / code | `1500` | `1500` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > ipv6 mtu | IPv6 MTU (ipv6 mtu), 0 = not set | 0/1 flag | `0` | `0` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > PPP Authentication | Legacy PPP authentication field (stays 2; use PPP > Authentication) | number / code | `2` | `2` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > DHCP client enable | Interface gets its address by DHCP (ip address dhcp) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > IP Unnumberred Port | Interface borrowed by ip unnumbered | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > IPv6 Unnumberred Port | Interface borrowed by ipv6 unnumbered | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > ND Suppressed RA | ipv6 nd ra suppress (1 = RAs suppressed) | 0/1 flag | `0` | `0` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > ND IPv6 DNS Addresses | List of RA DNS server (empty when none configured) | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > IP Proxy-ARP | Proxy ARP on (1) / off (0) | 0/1 flag | `1` | `1` = interface vlan 10 SVI / default | created by: interface vlan 10 SVI |
| Ports > <port> > Crypto Map | Crypto map applied to the interface | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > Default IP Address Pool | peer default ip address pool | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > Default IPv6 Address Pool | peer default ipv6 pool | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > IP Eigrp Authentication | EIGRP authentication on the interface | text / list (empty by default) | `(empty)` |  | created by: interface vlan 10 SVI |
| Ports > <port> > SwitchPort | Layer 2 switchport (1) or routed port (0 = no switchport) | 0/1 flag | (appears only when configured) | `1` | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Port Security > Enabled | Enabled (1) / disabled (0) | 0/1 flag | (appears only when configured) | `1` = switchport port-security | created by: switchport port-security |
| Ports > <port> > Port Security > MAC > 0001.0001.0001 | (meaning inferred from the item name) | MAC address | (appears only when configured) | `0001.0001.0001` | created by: port-security mac-address 0001.0001.0001 |
| Ports > <port> > Port Security > Violation | Port-security violation mode | number / code | (appears only when configured) | `0` = shutdown (default) / switchport port-security; `1` = protect / port-security violation protect; `2` = restrict / port-security violation restrict | port-security violation protect; port-security violation restrict; port-security violation shutdown |
| Ports > <port> > Port Security > Max Secure Mac | switchport port-security maximum | number / code | (appears only when configured) | `1` = switchport port-security; `3` = port-security maximum 3 | port-security maximum 3 |
| Ports > <port> > Port Security > Sticky Enabled | port-security mac-address sticky (1 on) | 0/1 flag | (appears only when configured) | `0` = switchport port-security; `1` = port-security mac-address sticky | port-security mac-address sticky |
| Ports > <port> > Port Security > Sticky MAC | MACs learned by sticky | text / list (empty by default) | (appears only when configured) | `(empty)` | created by: switchport port-security |
| Ports > <port> > Port Security > Aging Time | Port-security aging time, minutes | number / code | (appears only when configured) | `0` = switchport port-security; `10` = port-security aging time 10 | port-security aging time 10 |
| Ports > <port> > Channel Group | EtherChannel group number | number / code | (appears only when configured) | `1` = channel-group 1 mode active; `2` = channel-group 2 mode passive; `3` = channel-group 3 mode desirable; `4` = channel-group 4 mode auto; `5` = channel-group 5 mode on | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Channel mode | EtherChannel mode | number / code | (appears only when configured) | `1` = active / channel-group 1 mode active; `2` = auto / channel-group 4 mode auto; `3` = desirable / channel-group 3 mode desirable; `4` = on / channel-group 5 mode on; `5` = passive / channel-group 2 mode passive | (see codes) |
| Ports > <port> > Channel protocol | EtherChannel protocol | 0/1 flag | (appears only when configured) | `0` = channel-group 1 mode active / channel-group 2 mode passive | created by: channel-group 1 mode active; channel-group 2 mode passive |
| Ports > <port> > Trunk VLANs | List of allowed VLAN range (empty when none configured) | text / list (empty by default) | (appears only when configured) |  | created by: switchport trunk allowed vlan none |
| Ports > <port> > Port Security > MAC | Static secure MAC addresses | text / list (empty by default) | (appears only when configured) |  | created by: switchport port-security |

## Custom Variables

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Custom Variables > PT_MODEL | Custom variable: model name | text | `2960-24TT` |  |  |
| Custom Variables > PT_VERSION | Custom variable: model version | text | `15.0` |  |  |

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

## Startup Config

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Startup Config | Number of lines in the saved startup-config (0 = never saved / erased). Set by copy running-config startup-config; the saved lines are under IOS Configuration > Startup Configuration > LINES | 0/1 flag | `0` |  |  |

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
| DNS > IPv6 Name Server | IPv6 DNS server | IPv4 address | `0.0.0.0` |  |  |
| DNS > IP	Host Header | List of static host entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DNS > IPv6 Host Header | List of static IPv6 host entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DNS > IP	Host Header > <static host entry> | One entry per static host entry; the value is the entry's text | IPv4 address | (appears only when configured) | `10.5.5.5` | created by: ip host www 10.5.5.5 |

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
| Console Line > Session Limit | session-limit | 0/1 flag | `0` |  |  |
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
| VTY Lines > <line> > Speed | Line speed, baud | number / code | `9600` |  |  |
| VTY Lines > <line> > Data Bits | Data bits | number / code | `8` |  |  |
| VTY Lines > <line> > Parity | Parity | number / code | `2` | `0` = even; `1` = mark; `2` = none; `3` = odd; `4` = space | (see codes) |
| VTY Lines > <line> > Stop Bits | Stop bits | number / code | `2` |  |  |
| VTY Lines > <line> > Flow Control | Flow control | 0/1 flag | `0` |  |  |
| VTY Lines > <line> > Transport Input | Allowed inbound protocols (transport input), bitmask | number / code | `2147483647` | `0` = none / vty transport input none; `1` = telnet / vty transport input telnet; `2` = ssh / vty transport input ssh; `2147483647` = all / vty transport input all | vty transport input none; vty transport input telnet; vty transport input ssh |
| VTY Lines > <line> > Transport Output | Allowed outbound protocols (transport output), bitmask | number / code | `2147483647` | `0` = vty transport output none / vty transport output none (side effect); `1` = vty transport output telnet / vty transport output telnet (side effect); `2` = vty transport output ssh / vty transport output ssh (side effect); `2147483647` = vty transport output all / vty transport output all (side effect) | vty transport output none; vty transport output telnet; vty transport output ssh |
| VTY Lines > <line> > History Size | Command history size | number / code | `10` | `10` = default; `20` = vty history size 20 / vty history size 20 (side effect) | vty history size 20 |
| VTY Lines > <line> > MOTD Banner | Show MOTD banner on this line (1 yes, 0 = no motd-banner) | 0/1 flag | `1` |  |  |
| VTY Lines > <line> > Login | Login method on the line | number / code | `1` | `0` = no login / vty no login; `1` = login (password) / vty login authentication VTY (side effect); `2` = login local | vty no login |
| VTY Lines > <line> > Password | Password | text | `(empty)` | `cisco`, `(empty)` | vty password cisco + login |
| VTY Lines > <line> > AAA Method List Name | AAA login list on the line (login authentication X) | text | `(empty)` | `VTY`, `(empty)` | vty login authentication VTY |
| VTY Lines > <line> > AAA Accounting Exec | AAA accounting list on the line (accounting exec X) | text | `(empty)` | `default`, `(empty)` | vty accounting exec default |
| VTY Lines > <line> > Session Limit | session-limit | 0/1 flag | `0` |  |  |
| VTY Lines > <line> > Access Class In | IPv4 ACL on the line inbound (access-class X in) | number / code | `(empty)` | `10` = vty access-class 10 in / vty access-class 10 in (side effect) | vty access-class 10 in |
| VTY Lines > <line> > Access Class Out | IPv4 ACL on the line outbound | text / list (empty by default) | `(empty)` |  |  |
| VTY Lines > <line> > Exec-timeout | exec-timeout, milliseconds (5 min 30 s = 330000; 0 = never) | number / code | `600000` |  |  |
| VTY Lines > <line> > Logging Synch | logging synchronous (1 on) | 0/1 flag | `0` | `0` = default; `1` = vty logging synchronous / vty logging synchronous (side effect) | vty logging synchronous |
| VTY Lines > <line> > Privilege Level | privilege level on the line | number / code | `1` | `1` = default; `15` = vty privilege level 15 / vty privilege level 15 (side effect) | vty privilege level 15 |
| VTY Lines > <line> > IPv6 Access-class In | IPv6 ACL on the line inbound | text / list (empty by default) | `(empty)` |  |  |
| VTY Lines > <line> > IPv6 Access-class Out | IPv6 ACL on the line outbound | text / list (empty by default) | `(empty)` |  |  |

## Banner login

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Banner login | banner login text | text / list (empty by default) | `(empty)` |  |  |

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
| Flash Files > <flash file> | One entry per flash file; the value is the entry's text | text | `c2960-lanbasek9-mz.150-2.SE4.bin` | `c2960-lanbasek9-mz.150-2.SE4.bin`, `vlan.dat` | created by: vlan 10 name SALES |

## Static MAC

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Static MAC | List of static MAC entry (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |

## NTP Client

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| NTP Client > NTP Authenticate | ntp authenticate (1 on) | 0/1 flag | `0` | `0` = default; `1` = ntp authentication-key 1 md5 cisco + authenticate + trusted-key | ntp authentication-key 1 md5 cisco + authenticate + trusted-key |
| NTP Client > Update Calendar | ntp update-calendar (1 on) | 0/1 flag | `0` |  |  |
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
| NTP > Update Calendar | ntp update-calendar (1 on) | 0/1 flag | `0` |  |  |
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

## Algorithm Settings

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Algorithm Settings > TCP > Maximum Number of Connections | Max TCP connections | number / code | `100` |  |  |
| Algorithm Settings > TCP > Maximum Number of Open Sessions | Max open TCP sessions | number / code | `1000` |  |  |
| Algorithm Settings > Switching > Storm Control Multipler | (meaning inferred from the item name) | number / code | `10` |  |  |

## Login Options

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Login Options > Login On Success | login on-success log (1 on) | 0/1 flag | `0` |  |  |
| Login Options > Login On Failure | login on-failure log (1 on) | 0/1 flag | `0` |  |  |
| Login Options > Blocking > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `0` |  |  |
| Login Options > Blocking > Duration | login block-for seconds | 0/1 flag | `0` |  |  |
| Login Options > Blocking > Attempts | login attempts before blocking | 0/1 flag | `0` |  |  |
| Login Options > Blocking > Period | login within seconds | 0/1 flag | `0` |  |  |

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

## VLANS

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| VLANS > <VLAN> > VLAN Name | VLAN name | text | `default`, `fddi-default`, `token-ring-default` … | `default`, `SALES`, `VOICE` … | created by: vlan 10 name SALES; vlan 20 / 99 |

## Default Gateway

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Default Gateway | Pool default router | IPv4 address | `0.0.0.0` | `10.1.1.2` | ip default-gateway; ip default-gateway 10.1.1.2 |

## VTP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| VTP > Domain Name | Domain name | text | `(empty)` | `CCNA` | vtp domain CCNA / password cisco |
| VTP > VTP Mode | VTP mode | number / code | `0` | `0` = server / vtp mode server; `1` = client / vtp mode client; `2` = transparent / vtp mode transparent | vtp mode client; vtp mode transparent; vtp mode server |
| VTP > VTP Password | VTP password | text | `(empty)` | `cisco` | vtp domain CCNA / password cisco |
| VTP > VTP Version | VTP version | number / code | `1` | `1` = default; `2` = vtp version 2 | vtp version 2 |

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

## SNMP

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| SNMP > SNMP Communities | List of SNMP community (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| SNMP > Trap Receivers | SNMP trap receivers | text / list (empty by default) | `(empty)` |  |  |
| SNMP > SNMP Communities > <SNMP community> | One entry per SNMP community; the value is the entry's text | 0/1 flag | (appears only when configured) | `0` = snmp-server community public ro; `1` = snmp-server community private rw | created by: snmp-server community public ro; snmp-server community private rw |

## EtherChannel

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| EtherChannel > Load Balance Method | port-channel load-balance method | number / code | `6` | `1` = dst-ip / port-channel load-balance dst-ip; `2` = dst-mac / port-channel load-balance dst-mac; `3` = src-dst-ip / port-channel load-balance src-dst-ip; `4` = src-dst-mac / port-channel load-balance src-dst-mac; `5` = src-ip / port-channel load-balance src-ip; `6` = default (src-mac) / port-channel load-balance src-mac | port-channel load-balance dst-mac; port-channel load-balance src-dst-mac; port-channel load-balance src-ip |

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

## DHCP Snooping

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Snooping > Enabled | Enabled (1) / disabled (0) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp snooping | ip dhcp snooping |
| DHCP Snooping > MAC Address | MAC address in use (mac-address overrides the BIA) | 0/1 flag | `1` | `0` = no ip dhcp snooping verify mac-address; `1` = default | no ip dhcp snooping verify mac-address |
| DHCP Snooping > Option 82 Inserted | DHCP snooping inserts option 82 (1 yes) | 0/1 flag | `1` | `0` = no ip dhcp snooping information option; `1` = default | no ip dhcp snooping information option |
| DHCP Snooping > Option 82 Trusted | ip dhcp snooping information option allow-untrusted (1 yes) | 0/1 flag | `0` | `0` = default; `1` = ip dhcp snooping information option allow-untrusted | ip dhcp snooping information option allow-untrusted |
| DHCP Snooping > VLANs | List of VLAN (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| DHCP Snooping > VLANs > <VLAN> | One entry per VLAN; the value is the entry's text | 0/1 flag | (appears only when configured) | `1` = ip dhcp snooping vlan 1 | created by: ip dhcp snooping vlan 1 |

## DHCP Snooping Binding DB Agent

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| DHCP Snooping Binding DB Agent > Flash | DHCP snooping database URL | text | `(empty)` | `snoop.db` | ip dhcp snooping database flash:snoop.db / write-delay |
| DHCP Snooping Binding DB Agent > Write Delay | DHCP snooping database write-delay, seconds | number / code | `300` | `60` = ip dhcp snooping database flash:snoop.db / write-delay; `300` = default | ip dhcp snooping database flash:snoop.db / write-delay |

## Dot1x System-Auth-Control

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Dot1x System-Auth-Control | (meaning inferred from the item name) | 0/1 flag | `0` | `0` = default; `1` = dot1x system-auth-control | dot1x system-auth-control |

## ACL

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| ACL | List of access list (name or number) (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| ACL > <access list (name or number)> | One entry per access list (name or number); the value is the entry's text | text | (appears only when configured) | `permit 10.1.1.0 0.0.0.255`, `permit 10.2.2.0 0.0.0.255`, `permit 10.3.3.0 0.0.0.255` … | created by: ip nat inside source list 1 pool P; ip nat inside source list 2 pool P2 overload |

## Monitor Sessions

| Item | What it represents | Format | Default | Values and meaning | Set by |
|---|---|---|---|---|---|
| Monitor Sessions | List of SPAN session (empty when none configured) | text / list (empty by default) | `(empty)` |  |  |
| Monitor Sessions > <SPAN session> | One entry per SPAN session; the value is the entry's text | text | (appears only when configured) | `monitor session 1 source interface Fa0/5`, `monitor session 1 destination interface Fa0/6` | created by: monitor session 1 (SPAN) |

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
| no switchport (g1/0/4 routed) | no (rejected or already set) |
| switchport (g1/0/4 back) | no (rejected or already set) |
| spanning-tree mode mst | no (rejected or already set) |
| vtp mode off | no (rejected or already set) |
| vtp version 3 | no (rejected or already set) |
| mls qos | yes |
| udld enable? / errdisable recovery | no (rejected or already set) |
| interface vlan 1 ip (L2 mgmt) | no (rejected or already set) |
| logging on | no (rejected or already set) |
| console login | no (rejected or already set) |
| console login local | no (rejected or already set) |
| console no login | no (rejected or already set) |
| console session-limit 3 | no (rejected or already set) |
| vty login local | no (rejected or already set) |
| vty ipv6 access-class V6 in | no (rejected or already set) |
| vty exec-timeout 10 0 | no (rejected or already set) |
| vty 5 15 login local (extra lines) | no (rejected or already set) |
| security passwords min-length 10 | no (rejected or already set) |
| banner login #Login# | no (rejected or already set) |
| login block-for 60 attempts 3 within 30 | no (rejected or already set) |
| login on-success log | no (rejected or already set) |
| login on-failure log | no (rejected or already set) |
| no ip ftp passive | no (rejected or already set) |
| mac address-table static | no (rejected or already set) |
| config-register 0x2142 | no (rejected or already set) |
| ip name-server 2001:4860::8888 (v6) | no (rejected or already set) |
| ipv6 host www6 2001:db8::5 | no (rejected or already set) |
| secure boot-image / boot-config | no (rejected or already set) |
| ntp update-calendar | no (rejected or already set) |
| snmp-server host 10.9.9.9 public | no (rejected or already set) |
| aaa new-model | no (rejected or already set) |
| radius-server host + key (legacy) | yes |
| radius server R1 (new style) | no (rejected or already set) |
| radius-server key global | yes |
| tacacs-server host + key | yes |
| tacacs-server key global | yes |
| privilege exec level 5 show running-config | no (rejected or already set) |
| parser view SHOWONLY | no (rejected or already set) |
| no ip routing | no (rejected or already set) |
| ip routing | no (rejected or already set) |
| no ip cef | no (rejected or already set) |
| ip cef | no (rejected or already set) |
| ip route 0.0.0.0/0 10.1.1.2 | no (rejected or already set) |
| ip route 192.168.5.0/24 exit-interface AD 5 | no (rejected or already set) |
| ip route 192.168.6.0/24 fully specified | no (rejected or already set) |
| ip default-network 10.0.0.0 | no (rejected or already set) |
| no ip forward-protocol udp tftp | no (rejected or already set) |
| ipv6 unicast-routing | no (rejected or already set) |
| ipv6 route ::/0 2001:db8:1::2 | no (rejected or already set) |
| ipv6 route 2001:db8:9::/64 exit-interface | no (rejected or already set) |
| ipv6 general-prefix GP 2001:db8:100::/48 | no (rejected or already set) |
| ipv6 local pool LP6 | no (rejected or already set) |
| no ip dhcp relay information option (relay off?) | no (rejected or already set) |
| ip dhcp subscriber-id | no (rejected or already set) |
| ip nat inside source static 10.1.1.5 203.0.113.5 | no (rejected or already set) |
| ip nat inside source static tcp (port forward) | no (rejected or already set) |
| ip nat outside source static | no (rejected or already set) |
| ip nat pool P (netmask) | no (rejected or already set) |
| ip nat pool P2 (prefix-length) | no (rejected or already set) |
| ipv6 nat prefix (NAT64) | no (rejected or already set) |
| ipv6 nat v4v6 / v6v4 static | no (rejected or already set) |
| ipv6 nat v6v4 pool | no (rejected or already set) |
| ipv6 access-list V6-WEB | no (rejected or already set) |
| router ospf 1 basics | no (rejected or already set) |
| ospf passive-interface | no (rejected or already set) |
| ospf passive-interface default | no (rejected or already set) |
| ospf no passive-interface | no (rejected or already set) |
| ospf default-information originate | no (rejected or already set) |
| ospf default-information originate always | no (rejected or already set) |
| ospf auto-cost reference-bandwidth 1000 | no (rejected or already set) |
| ospf area 1 stub | no (rejected or already set) |
| ospf area 1 stub no-summary | no (rejected or already set) |
| ospf area 2 nssa | no (rejected or already set) |
| ospf area 1 default-cost 20 | no (rejected or already set) |
| ospf area 0 authentication | no (rejected or already set) |
| ospf area 0 authentication message-digest | no (rejected or already set) |
| ospf area 1 range | no (rejected or already set) |
| ospf redistribute static subnets | no (rejected or already set) |
| ospf redistribute connected | no (rejected or already set) |
| ospf log-adjacency-changes | no (rejected or already set) |
| ospf distance 100 | no (rejected or already set) |
| router eigrp 10 basics | no (rejected or already set) |
| eigrp auto-summary | no (rejected or already set) |
| eigrp no auto-summary | no (rejected or already set) |
| eigrp variance 2 | no (rejected or already set) |
| eigrp passive-interface | no (rejected or already set) |
| eigrp passive-interface default | no (rejected or already set) |
| eigrp redistribute static | no (rejected or already set) |
| eigrp metric weights / maximum-paths | no (rejected or already set) |
| eigrp distance 80 170 | no (rejected or already set) |
| router rip | no (rejected or already set) |
| rip version 2 | no (rejected or already set) |
| rip version 1 | no (rejected or already set) |
| rip version 2 (back) | no (rejected or already set) |
| rip no auto-summary | no (rejected or already set) |
| rip default-information originate | no (rejected or already set) |
| rip passive-interface | no (rejected or already set) |
| rip passive-interface default | no (rejected or already set) |
| rip redistribute static | no (rejected or already set) |
| rip timers basic 10 60 60 80 | no (rejected or already set) |
| rip distance 100 | no (rejected or already set) |
| ipv6 router rip RIPNG | no (rejected or already set) |
| ipv6 router eigrp 20 settings | no (rejected or already set) |
| ipv6 router ospf 1 settings | no (rejected or already set) |
| router bgp 65001 basics | no (rejected or already set) |
| bgp log-neighbor-changes | no (rejected or already set) |
| bgp no synchronization | no (rejected or already set) |
| bgp timers 30 90 | no (rejected or already set) |
| bgp distance 20 200 200 | no (rejected or already set) |
| bgp redistribute static / internal | no (rejected or already set) |
| bgp neighbor next-hop-self / description | no (rejected or already set) |
| ip inspect name FW settings | no (rejected or already set) |
| ip inspect alert-off / audit-trail | no (rejected or already set) |
| ip inspect timers | no (rejected or already set) |
| ip inspect max-incomplete / one-minute | no (rejected or already set) |
| ip ips config location / notify | no (rejected or already set) |
| no ip ips notify log | no (rejected or already set) |
| zone security IN / OUT + zone-pair | no (rejected or already set) |
| zone-member security IN-ZONE on interface | no (rejected or already set) |
| class-map match-all C-ALL | no (rejected or already set) |
| class-map match-any C-ANY (dscp) | no (rejected or already set) |
| policy-map QOS (priority / bandwidth / police) | no (rejected or already set) |
| service-policy output QOS on interface | no (rejected or already set) |
| parameter-map type inspect PM | no (rejected or already set) |
| priority-list 1 | no (rejected or already set) |
| queue-list 1 | no (rejected or already set) |
| key chain KC2 key 1 | no (rejected or already set) |
| crypto isakmp policy 10 (aes 256 / sha / pre-share / group 5 / lifetime) | no (rejected or already set) |
| isakmp encryption des | no (rejected or already set) |
| isakmp encryption 3des | no (rejected or already set) |
| isakmp encryption aes | no (rejected or already set) |
| isakmp encryption aes 192 | no (rejected or already set) |
| isakmp encryption aes 256 | no (rejected or already set) |
| isakmp hash md5 | no (rejected or already set) |
| isakmp hash sha | no (rejected or already set) |
| isakmp hash sha256 | no (rejected or already set) |
| isakmp authentication rsa-sig | no (rejected or already set) |
| isakmp authentication pre-share | no (rejected or already set) |
| isakmp group 1 | no (rejected or already set) |
| isakmp group 2 | no (rejected or already set) |
| isakmp group 5 | no (rejected or already set) |
| isakmp group 14 | no (rejected or already set) |
| crypto isakmp key + address | no (rejected or already set) |
| crypto isakmp key + ipv6 address | no (rejected or already set) |
| crypto ipsec transform-set TS esp-aes esp-sha-hmac | no (rejected or already set) |
| crypto ipsec transform-set TS2 esp-3des esp-md5-hmac | no (rejected or already set) |
| crypto ipsec security-association lifetime seconds 1800 | no (rejected or already set) |
| crypto map on interface | no (rejected or already set) |
| crypto dynamic-map DMAP 10 | no (rejected or already set) |
| no crypto isakmp enable (if supported) | no (rejected or already set) |
| interface tunnel 0 (GRE) | no (rejected or already set) |
| ip local pool VPNPOOL | no (rejected or already set) |
| crypto isakmp client configuration group | no (rejected or already set) |
| flow record / exporter / monitor | no (rejected or already set) |
| ip flow monitor on interface | no (rejected or already set) |
| telephony-service / ephone-dn / ephone | no (rejected or already set) |
| dial-peer voice 1 voip | no (rejected or already set) |
| ephone directory entry | no (rejected or already set) |
| bba-group pppoe GLOBAL | no (rejected or already set) |
| pppoe enable on interface | no (rejected or already set) |
| pppoe-client dial-pool-number 1 | no (rejected or already set) |
| dot1x pae supplicant (router port) | no (rejected or already set) |
| vtp domain CCNA / password / version 2 | no (rejected or already set) |
| service nagle | no (rejected or already set) |
| ip tcp mss 1400? (ip tcp adjust) | no (rejected or already set) |
| ip tcp synwait-time 10 | no (rejected or already set) |
| license boot level network-advantage | no (rejected or already set) |
| license boot level network-premier | no (rejected or already set) |
