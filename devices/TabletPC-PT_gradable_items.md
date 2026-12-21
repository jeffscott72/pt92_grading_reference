# TabletPC-PT: gradable items (PT 9.2)

Built-in ports: **Wireless0** (Port Type 13, 802.11n 2.4 GHz), **3G/4G Cell1** (Port Type 37), **Bluetooth** (Port Type 47). No Ethernet or RS 232 port, so no cabling items.
Wireless security items and codes work as in the [reference's Wireless section](../PT92_Gradable_Items_Reference.md#wireless). Graded in CCNA1 17.2.2: Wireless0 IP address and mask, Default Gateway, DNS Server.

| Item | Meaning | Default | Values |
|---|---|---|---|
| `Device Model` | Hardware model of the device | `TabletPC-PT` |  |
| `Custom Model Name` | Custom model name set for the device | `(empty)` |  |
| `Device Type` | Device category code (0 router, 1 switch, 16 multilayer switch, ...) | `19` |  |
| `Power` | Powered on (1) or off (0); on a port, 1 = not administratively shut down | `1` | `0` ← dev setPower false; `1` ← dev setPower true |
| `In Physical Shape` | Physical-workspace shape the device sits in | `(empty)` |  |
| `In Logical Shape` | Logical-workspace shape the device sits in | `(empty)` |  |
| `Ports > <port> > Access-group In` | IPv4 ACL applied inbound (ip access-group X in) | `(empty)` |  |
| `Ports > <port> > Access-group Out` | IPv4 ACL applied outbound (ip access-group X out) | `(empty)` |  |
| `Ports > <port> > IPv6 Traffic Filter In` | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | `(empty)` |  |
| `Ports > <port> > IPv6 Traffic Filter Out` | IPv6 ACL applied outbound | `(empty)` |  |
| `Ports > <port> > Power` | Powered on (1) or off (0); on a port, 1 = not administratively shut down | `1` | `0` ← dev setPower false; `1` ← dev setPower true |
| `Ports > <port> > Port Type` | Port type code (3 = FastEthernet copper, 19 = RS-232, 44 = USB, ...) | `13` |  |
| `Ports > <port> > ARP Timeout` | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | `14400000` |  |
| `Ports > <port> > BIA` | Burned-in MAC address | `0006.2AE5.8D49` |  |
| `Ports > <port> > MAC Address` | MAC address in use (mac-address overrides the BIA) | `0006.2AE5.8D49` | `0000.1111.3333` ← port setMacAddress 0000.1111.3333 |
| `Ports > <port> > Wireless Links` | Current wireless association | `(empty)` |  |
| `Ports > <port> > Port Up` | Line protocol up (1) or down (0) | `1` |  |
| `Ports > <port> > IP Address` | IPv4 / IPv6 address | `0.0.0.0` | `10.1.1.10` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.11` ← port setIpSubnetMask 10.1.1.11/24 |
| `Ports > <port> > Subnet Mask` | IPv4 subnet mask | `0.0.0.0` | `255.255.255.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 |
| `Ports > <port> > IPv6 Enable` | An IPv6 address is configured / IPv6 on (1) | `0` | `1` ← cmd ipv6config 2001:db8:1::10/64 |
| `Ports > <port> > Auto Config` | IPv6 set to Automatic (SLAAC) (1) | `0` |  |
| `Ports > <port> > Link Local` | IPv6 link-local address | `FE80::206:2AFF:FEE5:8D49` | `FE80::5` ← port setIpv6LinkLocal FE80::5 |
| `Ports > <port> > Ipv6 Addresses` | List of IPv6 address (empty when none configured) | `(empty)` |  |
| `Ports > <port> > Ipv6 Address` | List of IPv6 address (empty when none configured) | `(empty)` |  |
| `Ports > <port> > mtu` | Interface MTU (mtu) | `1500` | `1400` ← port setMtu 1400 |
| `Ports > <port> > ip mtu` | IP MTU (ip mtu) | `1500` |  |
| `Ports > <port> > ipv6 mtu` | IPv6 MTU (ipv6 mtu), 0 = not set | `0` |  |
| `Ports > <port> > PPP Authentication` | Legacy PPP authentication field (stays 2; use PPP > Authentication) | `2` |  |
| `Ports > <port> > DHCP client enable` | IP Configuration set to DHCP (1) or Static (0) | `1` | `1` ← dev setDhcpFlag true (DHCP mode); `0` ← dev setDhcpFlag false (static mode) |
| `Ports > <port> > IP Unnumberred Port` | Interface borrowed by ip unnumbered | `(empty)` |  |
| `Ports > <port> > IPv6 Unnumberred Port` | Interface borrowed by ipv6 unnumbered | `(empty)` |  |
| `Ports > <port> > ND Suppressed RA` | ipv6 nd ra suppress (1 = RAs suppressed) | `0` |  |
| `Ports > <port> > ND IPv6 DNS Addresses` | List of RA DNS server (empty when none configured) | `(empty)` |  |
| `Ports > <port> > Cellular Provider Name` | Cell provider (3G/4G Cell1) | `ptcellular` |  |
| `Custom Variables > PT_MODEL` | Custom variable: model name | `TabletPC-PT` |  |
| `Custom Variables > PT_VERSION` | Custom variable: model version | `1.0.0` |  |
| `Physical Location` | Location path in the physical workspace (city, building, closet, rack) | `Intercity,Home City,Corporate Office` |  |
| `Default Gateway` | IPv4 default gateway (IP Configuration > Gateway). NOTE: ipv6config with a gateway also writes the IPv6 gateway here | `0.0.0.0` | `10.1.1.1` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.254` ← dev setDefaultGateway 10.1.1.254; `0.0.0.0` ← cmd ipv6config 2001:db8:1::10/64; `2001:DB8:1::1` ← cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) |
| `DNS Server` | IPv4 DNS server (IP Configuration > DNS Server) | `0.0.0.0` | `8.8.8.8` ← DNS client server 8.8.8.8 |
| `Default Gateway IPv6` | IPv6 default gateway | `0.0.0.0` | `2001:DB8:1::1` ← cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) |
| `DNS Server IPv6` | IPv6 DNS server | `0.0.0.0` |  |
| `Wireless > SSID` | SSID the tablet joins | `Default` |  |
| `Wireless > Security Mode > Authen Type` | Authentication code (see the reference's Wireless section: 0 Disabled … 5 WPA2 Enterprise) | `0` |  |
| `Wireless > Security Mode > WEP Key` | WEP key | `(empty)` |  |
| `Wireless > Security Mode > PassPhrase` | WPA/WPA2 Personal passphrase | `(empty)` |  |
| `Wireless > Security Mode > Encryption Type` | Encryption code (0 none, 1 WEP-64, 2 WEP-128, 3 TKIP, 4 AES) | `0` |  |
| `Wireless > Security Mode > User Id` | WPA/WPA2 Enterprise user ID | `(empty)` |  |
| `Wireless > Security Mode > Password` | WPA/WPA2 Enterprise password | `(empty)` |  |
| `ACL` | List of access list (name or number) (empty when none configured) | `(empty)` |  |
| `ACLV6` | List of IPv6 access list (empty when none configured) | `(empty)` |  |
| `ISATAPCLIENT > ISATAPCLIENTENABLED` | ISATAP tunnel client on (1) | `0` |  |
| `ISATAPCLIENT > ISATAPROUTER` | ISATAP router address | `0.0.0.0` |  |
| `Email Client > Email User > Name` | Name | `(empty)` |  |
| `Email Client > Email User > Email` | Email client address | `(empty)` |  |
| `Email Client > Email User > Incoming Mail Server` | Email client POP3 server | `(empty)` |  |
| `Email Client > Email User > Outgoing Mail Server` | Email client SMTP server | `(empty)` |  |
| `Email Client > Email User > User Name` | User name | `(empty)` |  |
| `Email Client > Email User > User Password` | Password | `(empty)` |  |
| `Algorithm Settings > TCP > Maximum Number of Connections` | Max TCP connections | `100` |  |
| `Algorithm Settings > TCP > Maximum Number of Open Sessions` | Max open TCP sessions | `1000` |  |
| `Files > C Directory > sampleFile.txt` |  | `c:/sampleFile.txt` |  |
| `Files > Desktop > HomeRouter-PT-AC_v1.04.16_fw,0.bin` |  | `Desktop:/HomeRouter-PT-AC_v1.04.16_fw,0.bin` |  |
| `Files > Desktop > HomeRouter-PT-AC_v2.0_10.1.17_fw,0.bin` |  | `Desktop:/HomeRouter-PT-AC_v2.0_10.1.17_fw,0.bin` |  |
| `Files > Desktop > WRT300N-v1.03.6_fw,0.bin` |  | `Desktop:/WRT300N-v1.03.6_fw,0.bin` |  |
| `Files > Desktop > WRT300N-v1.1_1.51.2_fw,0.bin` |  | `Desktop:/WRT300N-v1.1_1.51.2_fw,0.bin` |  |
| `Bluetooth > Transmit Range` | Bluetooth range, metres | `10` |  |
| `Bluetooth > Discoverable` | Bluetooth discoverable (1) | `1` |  |
| `Bluetooth > Paired Devices` | Paired Bluetooth devices | `(empty)` |  |
| `Bluetooth > Beacon Broadcasting` | Bluetooth beacon on (1) | `0` |  |
| `Bluetooth > Beacon Frequency` | Beacon interval | `10` |  |
| `Bluetooth > Beacon UUID` | Beacon UUID | `{2f9ca4b5-83e5-4c1c-9241-7de9e4cc9187}` |  |
| `Bluetooth > Beacon Data` | Beacon data | `(empty)` |  |
| `PTP > Mode` | PTP clock mode (ordinary; becomes e2etransparent when the device is powered off) | `ordinary` | `e2etransparent` ← dev setPower false |
| `PTP > Priority1` | PTP priority1 | `128` |  |
| `PTP > Priority2` | PTP priority2 | `128` |  |
| `PTP > Port Data > Wireless0` |  | `` |  |
| `PTP > Port Data > 3G/4G Cell1` |  | `` |  |
| `PTP > Port Data > Bluetooth` | (meaning inferred from the item name) | `(empty)` |  |
| `NTP > Serive` | NTP service on (1) (PT spelling; Server's Services > NTP On/Off) | `0` |  |
| `NTP > Authentication` | NTP authentication enabled (1) | `0` |  |
| `NTP > Key` | NTP key number | `0` |  |
| `NTP > Password` | NTP key password | `(empty)` |  |
| `NTP > NTP Authenticate` | ntp authenticate (1 on) | `0` |  |
| `NTP > Update Calendar` | ntp update-calendar (1 on) | `0` |  |
| `NTP > Authentication Keys` | List of NTP key (empty when none configured) | `(empty)` |  |
| `NTP > Trusted Keys` | ntp trusted-key | `(empty)` |  |
| `NTP > NTP Server Information` | NTP server | `(empty)` |  |
| `NTP > Master` | NTP server is a time source (1 on a powered-on Server) | `0` |  |
