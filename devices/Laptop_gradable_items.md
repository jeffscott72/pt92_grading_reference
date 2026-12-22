# Laptop (Laptop-PT): every gradable item (Packet Tracer 9.2)

110 distinct gradable items. `<port>`, `<user>`, `<pool>`, `<name>` and `<file>` stand for one entry of a list. **Set by** names the IPC call or Command Prompt command that changed the item in testing (desktop GUI fields map to the same items: IP Configuration, Services tabs, Config tab).

Notes:

- `ipv6config <address>/<len> <gateway>` writes the IPv6 gateway into BOTH `Default Gateway IPv6` and `Default Gateway`. A check on the IPv4 gateway can fail after a student sets an IPv6 gateway in the Command Prompt.
- Powering the device off sets every port's `Power` to 0 and changes `PTP > Mode` to `e2etransparent`; on the Server it also sets `NTP > Serive` and `NTP > Master` to 0.
- Changing a DHCP pool's start IP recalculates `Max Users` (and the end IP inside `IPs`).

The Laptop's tree is identical to the PC's (same items, same defaults).

| Item | What it represents | Default | Values seen | Set by |
|---|---|---|---|---|
| Device Model | Hardware model of the device | `Laptop-PT` |  |  |
| Custom Model Name | Custom model name set for the device | `(empty)` |  |  |
| Device Type | Device category code (0 router, 1 switch, 16 multilayer switch, ...) | `18` |  |  |
| Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | `1` | `0` ← dev setPower false; `1` ← dev setPower true | dev setPower false; dev setPower true |
| In Physical Shape | Physical-workspace shape the device sits in | `(empty)` |  |  |
| In Logical Shape | Logical-workspace shape the device sits in | `(empty)` |  |  |
| Ports > <port> > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | `(empty)` |  |  |
| Ports > <port> > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | `(empty)` |  |  |
| Ports > <port> > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | `(empty)` |  |  |
| Ports > <port> > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | `(empty)` |  |  |
| Ports > <port> > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | `1`, `0` | `0` ← dev setPower false; `1` ← dev setPower true | port setPower false; port setPower true; dev setPower false |
| Ports > <port> > Port Type | Port type code (3 = FastEthernet copper, 19 = RS-232, 44 = USB, ...) | `3`, `47` |  |  |
| Ports > <port> > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | `14400000` |  |  |
| Ports > <port> > Bandwidth Auto Negotiate | Speed setting: autoNegotiate=true/false and bandwidth in kbps (speed / bandwidth) | `autoNegotiate=true bandwidth=100000` | `autoNegotiate=true bandwidth=10000` ← port setBandwidth 10000 | port setBandwidth 10000 |
| Ports > <port> > Duplex Auto Negotiate | Duplex setting: autoNegotiate=true/false and isFullDuplex=true/false (duplex) | `autoNegotiate=true isFullDuplex=false` | `autoNegotiate=true isFullDuplex=true` ← port setFullDuplex true | port setFullDuplex true |
| Ports > <port> > BIA | Burned-in MAC address | `000C.CFBC.08E1`, `0001.6465.E917` |  |  |
| Ports > <port> > MAC Address | MAC address in use (mac-address overrides the BIA) | `000C.CFBC.08E1`, `0001.6465.E917` | `0000.1111.3333` ← port setMacAddress 0000.1111.3333 | port setMacAddress 0000.1111.3333 |
| Ports > <port> > Link to  | Device/port this port is cabled to | `(empty)` |  |  |
| Ports > <port> > Link to <device> > Cable Fault | **Template row** (seen on a live link 2026-12-22; graded on the PT8200, C9200L and PC): the cable's authored fault, on both ends of the cable; appears only while a cable is connected | `None` | `None`, `CopperOpen`, `FiberBreak`, `TwoPair`, `OverLengthCopper` (also accepted: `CopperShort`, `SplitPair`, `FiberOverLength`, `FiberDirtyConnector`). Exact, case-sensitive match; a missing cable is Incorrect | no command; the student deletes the cable and draws a new one |
| Ports > <port> > Port Up | Line protocol up (1) or down (0) | `0` |  |  |
| Ports > <port> > IP Address | IPv4 / IPv6 address | `0.0.0.0` | `10.1.1.10` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.11` ← port setIpSubnetMask 10.1.1.11/24 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; port setIpSubnetMask 10.1.1.11/24 |
| Ports > <port> > Subnet Mask | IPv4 subnet mask | `0.0.0.0` | `255.255.255.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 |
| Ports > <port> > IPv6 Enable | An IPv6 address is configured / IPv6 on (1) | `0` | `1` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Auto Config | IPv6 set to Automatic (SLAAC) (1) | `0` |  |  |
| Ports > <port> > Link Local | IPv6 link-local address | `FE80::20C:CFFF:FEBC:8E1`, `0.0.0.0` | `FE80::5` ← port setIpv6LinkLocal FE80::5 | port setIpv6LinkLocal FE80::5 |
| Ports > <port> > Ipv6 Addresses | List of IPv6 address (empty when none configured) | `(empty)` |  | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address | List of IPv6 address (empty when none configured) | `(empty)` |  | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > mtu | Interface MTU (mtu) | `1500` | `1400` ← port setMtu 1400 | port setMtu 1400 |
| Ports > <port> > ip mtu | IP MTU (ip mtu) | `1500` |  |  |
| Ports > <port> > ipv6 mtu | IPv6 MTU (ipv6 mtu), 0 = not set | `0` |  |  |
| Ports > <port> > PPP Authentication | Legacy PPP authentication field (stays 2; use PPP > Authentication) | `2` |  |  |
| Ports > <port> > DHCP client enable | IP Configuration set to DHCP (1) or Static (0) | `0` | `1` ← dev setDhcpFlag true (DHCP mode); `0` ← dev setDhcpFlag false (static mode) | dev setDhcpFlag true (DHCP mode); dev setDhcpFlag false (static mode) |
| Ports > <port> > IP Unnumberred Port | Interface borrowed by ip unnumbered | `(empty)` |  |  |
| Ports > <port> > IPv6 Unnumberred Port | Interface borrowed by ipv6 unnumbered | `(empty)` |  |  |
| Ports > <port> > PPPOE Enabled | PPPoE server enabled on the interface (pppoe enable group X) | `0` |  |  |
| Ports > <port> > PPPOE Dial Pool Num List | PPPoE client dial-pool numbers | `(empty)` |  |  |
| Ports > <port> > PPPOE Group | BBA group used by pppoe enable | `(empty)` |  |  |
| Ports > <port> > dot1x enabled | 802.1X supplicant on a router port | `0` |  |  |
| Ports > <port> > dot1x username | 802.1X username | `(empty)` |  |  |
| Ports > <port> > dot1x password | 802.1X password | `(empty)` |  |  |
| Ports > <port> > ND Suppressed RA | ipv6 nd ra suppress (1 = RAs suppressed) | `0` |  |  |
| Ports > <port> > ND IPv6 DNS Addresses | List of RA DNS server (empty when none configured) | `(empty)` |  |  |
| Custom Variables > PT_MODEL | Custom variable: model name | `Laptop-PT` |  |  |
| Custom Variables > PT_VERSION | Custom variable: model version | `1.0.0` |  |  |
| Physical Location | Location path in the physical workspace (city, building, closet, rack) | `Intercity,Home City,Corporate Office` |  |  |
| RS232 > Speed | Console port speed, baud | `9600` |  |  |
| RS232 > Data Bits | Data bits | `8` |  |  |
| RS232 > Parity | Parity | `2` | `0` = even; `1` = mark; `2` = none; `3` = odd; `4` = space |  |
| RS232 > Stop Bits | Stop bits | `1` |  |  |
| RS232 > Flow Control | Flow control | `0` |  |  |
| RS232 > Transport Input | Allowed inbound protocols (transport input), bitmask | `2147483647` | `0` = none; `1` = telnet; `2` = ssh; `2147483647` = all |  |
| RS232 > Transport Output | Allowed outbound protocols (transport output), bitmask | `2147483647` |  |  |
| RS 232 > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | `(empty)` |  |  |
| RS 232 > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | `(empty)` |  |  |
| RS 232 > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | `(empty)` |  |  |
| RS 232 > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | `(empty)` |  |  |
| RS 232 > Port Type | Port type code (3 = FastEthernet copper, 19 = RS-232, 44 = USB, ...) | `19` |  |  |
| RS 232 > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | `14400000` |  |  |
| RS 232 > Link to  | Device/port this port is cabled to | `(empty)` |  |  |
| Default Gateway | IPv4 default gateway (IP Configuration > Gateway). NOTE: ipv6config with a gateway also writes the IPv6 gateway here | `0.0.0.0` | `10.1.1.1` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.254` ← dev setDefaultGateway 10.1.1.254; `0.0.0.0` ← cmd ipv6config 2001:db8:1::10/64; `2001:DB8:1::1` ← cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; dev setDefaultGateway 10.1.1.254; cmd ipv6config 2001:db8:1::10/64 |
| DNS Server | IPv4 DNS server (IP Configuration > DNS Server) | `0.0.0.0` | `8.8.8.8` ← DNS client server 8.8.8.8 | DNS client server 8.8.8.8 |
| Default Gateway IPv6 | IPv6 default gateway | `0.0.0.0` | `2001:DB8:1::1` ← cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) | cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) |
| DNS Server IPv6 | IPv6 DNS server | `0.0.0.0` |  |  |
| ACL | List of access list (name or number) (empty when none configured) | `(empty)` |  |  |
| ACLV6 | List of IPv6 access list (empty when none configured) | `(empty)` |  |  |
| ISATAPCLIENT > ISATAPCLIENTENABLED | ISATAP tunnel client on (1) | `0` |  |  |
| ISATAPCLIENT > ISATAPROUTER | ISATAP router address | `0.0.0.0` |  |  |
| Accessories > Microphone Connected | Microphone accessory attached (1) | `0` |  |  |
| Accessories > Headphone Connected | Headphone accessory attached (1) | `0` |  |  |
| Email Client > Email User > Name | Name | `(empty)` |  |  |
| Email Client > Email User > Email | Email client address | `(empty)` |  |  |
| Email Client > Email User > Incoming Mail Server | Email client POP3 server | `(empty)` |  |  |
| Email Client > Email User > Outgoing Mail Server | Email client SMTP server | `(empty)` |  |  |
| Email Client > Email User > User Name | User name | `(empty)` |  |  |
| Email Client > Email User > User Password | Password | `(empty)` |  |  |
| Algorithm Settings > TCP > Maximum Number of Connections | Max TCP connections | `100` |  |  |
| Algorithm Settings > TCP > Maximum Number of Open Sessions | Max open TCP sessions | `1000` |  |  |
| Files > <folder> > <file> | File on the device's file system (value = path) | `c:/sampleFile.txt`, `Desktop:/HomeRouter-PT-AC_v1.04.16_fw,0.bin` |  |  |
| Bluetooth > Transmit Range | Bluetooth range, metres | `10` |  |  |
| Bluetooth > Discoverable | Bluetooth discoverable (1) | `1` |  |  |
| Bluetooth > Paired Devices | Paired Bluetooth devices | `(empty)` |  |  |
| Bluetooth > Beacon Broadcasting | Bluetooth beacon on (1) | `0` |  |  |
| Bluetooth > Beacon Frequency | Beacon interval | `10` |  |  |
| Bluetooth > Beacon UUID | Beacon UUID | `{19333ebe-5364-475f-8cd8-66eb7dff1b7f}` |  |  |
| Bluetooth > Beacon Data | Beacon data | `(empty)` |  |  |
| PTP > Mode | PTP clock mode (ordinary; becomes e2etransparent when the device is powered off) | `ordinary` | `e2etransparent` ← dev setPower false | dev setPower false |
| PTP > Priority1 | PTP priority1 | `128` |  |  |
| PTP > Priority2 | PTP priority2 | `128` |  |  |
| PTP > Port Data > <port> > State | PTP port state | `FAULTY` |  |  |
| PTP > Port Data > <port> > Announce Interval | PTP announce interval | `1` |  |  |
| PTP > Port Data > <port> > Announce Timeout | PTP announce timeout | `3` |  |  |
| PTP > Port Data > <port> > Delay Request Interval | PTP delay-request interval | `5` |  |  |
| PTP > Port Data > <port> > Sync Interval | PTP sync interval | `0` |  |  |
| PTP > Port Data > <port> > Sync Fault Limit | PTP sync fault limit | `500000000` |  |  |
| PTP > Port Data > Bluetooth | (meaning inferred from the item name) | `(empty)` |  |  |
| NTP > Serive | NTP service on (1) (PT spelling; Server's Services > NTP On/Off) | `0` |  |  |
| NTP > Authentication | NTP authentication enabled (1) | `0` |  |  |
| NTP > Key | NTP key number | `0` |  |  |
| NTP > Password | NTP key password | `(empty)` |  |  |
| NTP > NTP Authenticate | ntp authenticate (1 on) | `0` |  |  |
| NTP > Update Calendar | ntp update-calendar (1 on) | `0` |  |  |
| NTP > Authentication Keys | List of NTP key (empty when none configured) | `(empty)` |  |  |
| NTP > Trusted Keys | ntp trusted-key | `(empty)` |  |  |
| NTP > NTP Server Information | NTP server | `(empty)` |  |  |
| NTP > Master | NTP server is a time source (1 on a powered-on Server) | `0` |  |  |
| Ports > <port> > Ipv6 Addresses > <n> > IP Address | IPv4 / IPv6 address | (appears only when configured) | `2001:DB8:1::10` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Addresses > <n> > Prefix | IPv6 prefix length / prefix | (appears only when configured) | `64` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Addresses > <n> > Type | IPv6 address type code | (appears only when configured) | `0` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address > <address> > IP Address | IPv4 / IPv6 address | (appears only when configured) | `2001:DB8:1::10` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address > <address> > Prefix | IPv6 prefix length / prefix | (appears only when configured) | `64` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address > <address> > Type | IPv6 address type code | (appears only when configured) | `0` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |

## With a wireless NIC

If the wired NIC is swapped for a wireless card, `Ports > FastEthernet0` is replaced by `Ports > Wireless0` and a `Wireless` section (SSID, authentication, encryption, keys) is added. See the reference's Wireless section (PT92_Gradable_Items_Reference.md).
