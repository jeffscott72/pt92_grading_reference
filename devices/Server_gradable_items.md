# Server (Server-PT): every gradable item (Packet Tracer 9.2)

145 distinct gradable items. `<port>`, `<user>`, `<pool>`, `<name>` and `<file>` stand for one entry of a list. **Set by** names the IPC call or Command Prompt command that changed the item in testing (desktop GUI fields map to the same items: IP Configuration, Services tabs, Config tab).

Notes:

- `ipv6config <address>/<len> <gateway>` writes the IPv6 gateway into BOTH `Default Gateway IPv6` and `Default Gateway`. A check on the IPv4 gateway can fail after a student sets an IPv6 gateway in the Command Prompt.
- Powering the device off sets every port's `Power` to 0 and changes `PTP > Mode` to `e2etransparent`; on the Server it also sets `NTP > Serive` and `NTP > Master` to 0.
- Changing a DHCP pool's start IP recalculates `Max Users` (and the end IP inside `IPs`).

| Item | What it represents | Default | Values seen | Set by |
|---|---|---|---|---|
| Device Model | Hardware model of the device | `Server-PT` |  |  |
| Custom Model Name | Custom model name set for the device | `(empty)` |  |  |
| Device Type | Device category code (0 router, 1 switch, 16 multilayer switch, ...) | `9` |  |  |
| Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | `1` | `0` ← dev setPower false; `1` ← dev setPower true | dev setPower false; dev setPower true |
| In Physical Shape | Physical-workspace shape the device sits in | `(empty)` |  |  |
| In Logical Shape | Logical-workspace shape the device sits in | `(empty)` |  |  |
| Ports > <port> > Access-group In | IPv4 ACL applied inbound (ip access-group X in) | `(empty)` |  |  |
| Ports > <port> > Access-group Out | IPv4 ACL applied outbound (ip access-group X out) | `(empty)` |  |  |
| Ports > <port> > IPv6 Traffic Filter In | IPv6 ACL applied inbound (ipv6 traffic-filter X in) | `(empty)` |  |  |
| Ports > <port> > IPv6 Traffic Filter Out | IPv6 ACL applied outbound | `(empty)` |  |  |
| Ports > <port> > Power | Powered on (1) or off (0); on a port, 1 = not administratively shut down | `1` | `0` ← dev setPower false; `1` ← dev setPower true | port setPower false; port setPower true; dev setPower false |
| Ports > <port> > Port Type | Port type code (3 = FastEthernet copper, 19 = RS-232, 44 = USB, ...) | `3` |  |  |
| Ports > <port> > ARP Timeout | ARP cache timeout, in milliseconds (arp timeout, entered in seconds) | `14400000` |  |  |
| Ports > <port> > Bandwidth Auto Negotiate | Speed setting: autoNegotiate=true/false and bandwidth in kbps (speed / bandwidth) | `autoNegotiate=true bandwidth=100000` | `autoNegotiate=true bandwidth=10000` ← port setBandwidth 10000 | port setBandwidth 10000 |
| Ports > <port> > Duplex Auto Negotiate | Duplex setting: autoNegotiate=true/false and isFullDuplex=true/false (duplex) | `autoNegotiate=true isFullDuplex=false` | `autoNegotiate=true isFullDuplex=true` ← port setFullDuplex true | port setFullDuplex true |
| Ports > <port> > BIA | Burned-in MAC address | `00D0.D313.63B5` |  |  |
| Ports > <port> > MAC Address | MAC address in use (mac-address overrides the BIA) | `00D0.D313.63B5` | `0000.1111.3333` ← port setMacAddress 0000.1111.3333 | port setMacAddress 0000.1111.3333 |
| Ports > <port> > Link to  | Device/port this port is cabled to | `(empty)` |  |  |
| Ports > <port> > Link to <device> > Cable Fault | **Template row** (seen on a live link 2026-12-22; graded on the PT8200, C9200L and PC): the cable's authored fault, on both ends of the cable; appears only while a cable is connected | `None` | `None`, `CopperOpen`, `FiberBreak`, `TwoPair`, `OverLengthCopper` (also accepted: `CopperShort`, `SplitPair`, `FiberOverLength`, `FiberDirtyConnector`). Exact, case-sensitive match; a missing cable is Incorrect | no command; the student deletes the cable and draws a new one |
| Ports > <port> > Port Up | Line protocol up (1) or down (0) | `0` |  |  |
| Ports > <port> > IP Address | IPv4 / IPv6 address | `0.0.0.0` | `10.1.1.10` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.11` ← port setIpSubnetMask 10.1.1.11/24 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; port setIpSubnetMask 10.1.1.11/24 |
| Ports > <port> > Subnet Mask | IPv4 subnet mask | `0.0.0.0` | `255.255.255.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 |
| Ports > <port> > IPv6 Enable | An IPv6 address is configured / IPv6 on (1) | `0` | `1` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Auto Config | IPv6 set to Automatic (SLAAC) (1) | `0` |  |  |
| Ports > <port> > Link Local | IPv6 link-local address | `FE80::2D0:D3FF:FE13:63B5` | `FE80::5` ← port setIpv6LinkLocal FE80::5 | port setIpv6LinkLocal FE80::5 |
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
| Custom Variables > PT_MODEL | Custom variable: model name | `Server-PT` |  |  |
| Custom Variables > PT_VERSION | Custom variable: model version | `1.0.0` |  |  |
| Physical Location | Location path in the physical workspace (city, building, closet, rack) | `Intercity,Home City,Corporate Office,Main Wiring C` |  |  |
| Default Gateway | IPv4 default gateway (IP Configuration > Gateway). NOTE: ipv6config with a gateway also writes the IPv6 gateway here | `0.0.0.0` | `10.1.1.1` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.254` ← dev setDefaultGateway 10.1.1.254; `0.0.0.0` ← cmd ipv6config 2001:db8:1::10/64; `2001:DB8:1::1` ← cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; dev setDefaultGateway 10.1.1.254; cmd ipv6config 2001:db8:1::10/64 |
| DNS Server | IPv4 DNS server (IP Configuration > DNS Server) | `0.0.0.0` | `8.8.8.8` ← DNS client server 8.8.8.8 | DNS client server 8.8.8.8 |
| Default Gateway IPv6 | IPv6 default gateway | `0.0.0.0` | `2001:DB8:1::1` ← cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) | cmd ipv6config 2001:db8:1::10/64 2001:db8:1::1 (with gateway) |
| DNS Server IPv6 | IPv6 DNS server | `0.0.0.0` |  |  |
| ACL | List of access list (name or number) (empty when none configured) | `(empty)` |  |  |
| ACLV6 | List of IPv6 access list (empty when none configured) | `(empty)` |  |  |
| ISATAPCLIENT > ISATAPCLIENTENABLED | ISATAP tunnel client on (1) | `0` |  |  |
| ISATAPCLIENT > ISATAPROUTER | ISATAP router address | `0.0.0.0` |  |  |
| TFTP > TFTP Enable | TFTP service on (1) | `1` |  |  |
| TFTP > ServerFiles > <file> | File stored on the server's service (value = path) | `tftp:/asa842-k8.bin`, `tftp:/asa923-k8.bin` |  |  |
| Algorithm Settings > TCP > Maximum Number of Connections | Max TCP connections | `100` |  |  |
| Algorithm Settings > TCP > Maximum Number of Open Sessions | Max open TCP sessions | `1000` |  |  |
| Files > <folder> > <file> | File on the device's file system (value = path) | `c:/sampleFile.txt`, `Desktop:/HomeRouter-PT-AC_v1.04.16_fw,0.bin` |  |  |
| PTP > Mode | PTP clock mode (ordinary; becomes e2etransparent when the device is powered off) | `ordinary` | `e2etransparent` ← dev setPower false | dev setPower false |
| PTP > Priority1 | PTP priority1 | `128` |  |  |
| PTP > Priority2 | PTP priority2 | `128` |  |  |
| PTP > Port Data > <port> > State | PTP port state | `FAULTY` |  |  |
| PTP > Port Data > <port> > Announce Interval | PTP announce interval | `1` |  |  |
| PTP > Port Data > <port> > Announce Timeout | PTP announce timeout | `3` |  |  |
| PTP > Port Data > <port> > Delay Request Interval | PTP delay-request interval | `5` |  |  |
| PTP > Port Data > <port> > Sync Interval | PTP sync interval | `0` |  |  |
| PTP > Port Data > <port> > Sync Fault Limit | PTP sync fault limit | `500000000` |  |  |
| NTP > Serive | NTP service on (1) (PT spelling; Server's Services > NTP On/Off) | `1` | `0` ← dev setPower false; `1` ← dev setPower true | dev setPower false; dev setPower true |
| NTP > Authentication | NTP authentication enabled (1) | `0` |  |  |
| NTP > Key | NTP key number | `0` |  |  |
| NTP > Password | NTP key password | `(empty)` |  |  |
| NTP > NTP Authenticate | ntp authenticate (1 on) | `0` |  |  |
| NTP > Update Calendar | ntp update-calendar (1 on) | `0` |  |  |
| NTP > Authentication Keys | List of NTP key (empty when none configured) | `(empty)` |  |  |
| NTP > Trusted Keys | ntp trusted-key | `(empty)` |  |  |
| NTP > NTP Server Information | NTP server | `(empty)` |  |  |
| NTP > Master | NTP server is a time source (1 on a powered-on Server) | `1` | `0` ← dev setPower false; `1` ← dev setPower true | dev setPower false; dev setPower true |
| DHCP Server List > DHCP > DHCP Enable | DHCP service on (1) for the server / for that interface | `0` | `1` ← DHCP on FastEthernet0 | DHCP on FastEthernet0 |
| DHCP Server List > DHCP > Pools > <pool> > IPs | Pool as one text block: name, network, default router, mask, start IP, end IP, DNS, WLC, max users | `serverPool ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0` |  | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; DHCP pool default router; DHCP pool DNS |
| DHCP Server List > DHCP > Pools > <pool> > Name | Name | `serverPool` |  |  |
| DHCP Server List > DHCP > Pools > <pool> > DNS Server | IPv4 DNS server (IP Configuration > DNS Server) | `0.0.0.0` | `10.1.1.20` ← DHCP pool DNS | DHCP pool DNS |
| DHCP Server List > DHCP > Pools > <pool> > Default Gateway | IPv4 default gateway (IP Configuration > Gateway). NOTE: ipv6config with a gateway also writes the IPv6 gateway here | `0.0.0.0` | `10.1.1.1` ← DHCP pool default router | DHCP pool default router |
| DHCP Server List > DHCP > Pools > <pool> > Start IP address | Pool network/start address | `0.0.0.0` | `10.1.1.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.100` ← DHCP pool start IP | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; DHCP pool start IP |
| DHCP Server List > DHCP > Pools > <pool> > Subnet mask | Pool subnet mask | `0.0.0.0` | `255.255.255.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 |
| DHCP Server List > DHCP > Pools > <pool> > Max Users | Addresses available in the pool | `512` | `156` ← DHCP pool start IP; `50` ← DHCP pool max users | DHCP pool start IP; DHCP pool max users |
| DHCP Server List > DHCP > Pools > <pool> > TFTP Server | Pool option 150 TFTP server | `0.0.0.0` |  |  |
| DHCP Server List > DHCP > Pools > <pool> > WLC Address | Pool option 43 WLC address | `0.0.0.0` |  |  |
| DHCP Server List > DHCP > Pools > <pool> > Domain Name | Domain name | `(empty)` |  |  |
| DHCP Server List > DHCP > Subscriber ID | ip dhcp subscriber-id | `0` |  |  |
| DHCP Server List > DHCP > DHCP Reservation | DHCP reservations | `(empty)` |  |  |
| DHCP Server List > DHCP Server (<port>) > DHCP Enable | DHCP service on (1) for the server / for that interface | `0` | `1` ← DHCP on FastEthernet0 | DHCP on FastEthernet0 |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > IPs | Pool as one text block: name, network, default router, mask, start IP, end IP, DNS, WLC, max users | `serverPool ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0 ⏎ 0.0.0.0` |  | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; DHCP pool default router; DHCP pool DNS |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Name | Name | `serverPool` |  |  |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > DNS Server | IPv4 DNS server (IP Configuration > DNS Server) | `0.0.0.0` | `10.1.1.20` ← DHCP pool DNS | DHCP pool DNS |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Default Gateway | IPv4 default gateway (IP Configuration > Gateway). NOTE: ipv6config with a gateway also writes the IPv6 gateway here | `0.0.0.0` | `10.1.1.1` ← DHCP pool default router | DHCP pool default router |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Start IP address | Pool network/start address | `0.0.0.0` | `10.1.1.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; `10.1.1.100` ← DHCP pool start IP | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1; DHCP pool start IP |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Network Address | Pool network address | `0.0.0.0` | `10.1.1.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Subnet mask | Pool subnet mask | `0.0.0.0` | `255.255.255.0` ← cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 | cmd ipconfig 10.1.1.10 255.255.255.0 10.1.1.1 |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Max Users | Addresses available in the pool | `512` | `156` ← DHCP pool start IP; `50` ← DHCP pool max users | DHCP pool start IP; DHCP pool max users |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > TFTP Server | Pool option 150 TFTP server | `0.0.0.0` |  |  |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > WLC Address | Pool option 43 WLC address | `0.0.0.0` |  |  |
| DHCP Server List > DHCP Server (<port>) > Pools > <pool> > Domain Name | Domain name | `(empty)` |  |  |
| DHCP Server List > DHCP Server (<port>) > Subscriber ID | ip dhcp subscriber-id | `0` |  |  |
| DHCP Server List > DHCP Server (<port>) > DHCP Reservation | DHCP reservations | `(empty)` |  |  |
| DHCPv6 > DHCPv6 Pools | List of DHCPv6 pool (empty when none configured) | `(empty)` |  |  |
| DHCPv6 > Local Pools | List of IPv6 local pool (empty when none configured) | `(empty)` |  |  |
| DNS > DNS Enable | DNS service on (1) | `0` | `1` ← DNS service on; `0` ← DNS service off | DNS service on; DNS service off |
| DNS > Resource Records | DNS records, one entry per name | `(empty)` |  | DNS A record `www.ccna.com` |
| HTTP > HTTP Enable | HTTP service on (1) | `1` | `0` ← HTTP off | HTTP off |
| HTTP > Server Files > <file> | File stored on the server's service (value = path) | `http:/copyrights.html`, `http:/cscoptlogo177x111.jpg` |  |  |
| HTTPS > HTTPS Enable | HTTPS service on (1) | `1` | `0` ← HTTPS off | HTTPS off |
| FTP > FTP Enable | FTP service on (1) | `1` |  |  |
| FTP > User Accounts > <user> > User Name | User name | `cisco` |  |  |
| FTP > User Accounts > <user> > User Password | Password | `cisco` |  |  |
| FTP > User Accounts > <user> > User Permission | FTP permissions as letters: R read, W write, D delete, N rename, L list | `RWDNL` |  |  |
| FTP > Server Files > <file> | File stored on the server's service (value = path) | `ftp:/asa842-k8.bin`, `ftp:/asa923-k8.bin` |  |  |
| SFTP > SFTP Enable | SFTP service on (1) | `1` |  |  |
| SFTP > User Accounts > <user> > User Name | User name | `cisco` |  |  |
| SFTP > User Accounts > <user> > User Password | Password | `cisco` |  |  |
| SFTP > User Accounts > <user> > User Permission | FTP permissions as letters: R read, W write, D delete, N rename, L list | `RWDNL` |  |  |
| SFTP > Server Files | File stored on the server's service (value = path) | `(empty)` |  |  |
| ACS > ACS Enabled | AAA service on (1) | `0` |  |  |
| ACS > Client Records | AAA network configuration (clients) | `(empty)` |  |  |
| ACS > User Setup | AAA user accounts | `(empty)` |  |  |
| RADIUS Server > Port | RADIUS port | `1645` |  |  |
| SYSLOG Server > Service | Syslog service on (1) | `1` | `0` ← SYSLOG off | SYSLOG off |
| Email Server > SMTP Service Enabled | SMTP on (1) | `1` | `0` ← SMTP off | SMTP off |
| Email Server > POP3 Service Enabled | POP3 on (1) | `1` | `0` ← POP3 off | POP3 off |
| Email Server > Domain Name | Domain name | `(empty)` |  |  |
| Email Server > Users | Email accounts | `(empty)` |  | Email user alice |
| IoE > IoE Enabled | IoE registration server on (1) | `0` |  |  |
| Ports > <port> > Ipv6 Addresses > <n> > IP Address | IPv4 / IPv6 address | (appears only when configured) | `2001:DB8:1::10` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Addresses > <n> > Prefix | IPv6 prefix length / prefix | (appears only when configured) | `64` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Addresses > <n> > Type | IPv6 address type code | (appears only when configured) | `0` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address > <address> > IP Address | IPv4 / IPv6 address | (appears only when configured) | `2001:DB8:1::10` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address > <address> > Prefix | IPv6 prefix length / prefix | (appears only when configured) | `64` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| Ports > <port> > Ipv6 Address > <address> > Type | IPv6 address type code | (appears only when configured) | `0` ← cmd ipv6config 2001:db8:1::10/64 | cmd ipv6config 2001:db8:1::10/64 |
| DNS > Resource Records > <name> > A Records | DNS A records for this name | (appears only when configured) |  | DNS CNAME web -> www; DNS NS record |
| DNS > Resource Records > <name> > NS Records > <value> | DNS record value | (appears only when configured) | `ns.ccna.com` ← DNS NS record | DNS NS record |
| DNS > Resource Records > <name> > SOA Records | DNS SOA records for this name | (appears only when configured) |  | DNS A record `www.ccna.com`; DNS CNAME web -> www; DNS NS record |
| DNS > Resource Records > <name> > SOA Records > <mailbox> > Primary Server Name | **Template row** (graded 2026-12-22): primary name server | (appears only when configured) | `ns1.lab.com`. Case-sensitive | Server Services tab > DNS > SOA record |
| DNS > Resource Records > <name> > SOA Records > <mailbox> > Mailbox | **Template row** (graded 2026-12-22): mailbox; it is also the entry's name, so another mailbox fails all six | (appears only when configured) | `admin.lab.com` | Server Services tab > DNS > SOA record |
| DNS > Resource Records > <name> > SOA Records > <mailbox> > Min TTL | **Template row** (graded 2026-12-22): minimum TTL | (appears only when configured) | `3600` | Server Services tab > DNS > SOA record |
| DNS > Resource Records > <name> > SOA Records > <mailbox> > Refresh Time | **Template row** (graded 2026-12-22): refresh time | (appears only when configured) | `900` | Server Services tab > DNS > SOA record |
| DNS > Resource Records > <name> > SOA Records > <mailbox> > Retry Time | **Template row** (graded 2026-12-22): retry time | (appears only when configured) | `600` | Server Services tab > DNS > SOA record |
| DNS > Resource Records > <name> > SOA Records > <mailbox> > Expire Time | **Template row** (graded 2026-12-22): expire time | (appears only when configured) | `86400` | Server Services tab > DNS > SOA record |
| DNS > Resource Records > <name> > CNAME Records | DNS CNAME records for this name | (appears only when configured) |  | DNS A record `www.ccna.com`; DNS NS record |
| DNS > Resource Records > <name> > NS Records | DNS NS records for this name | (appears only when configured) |  | DNS A record `www.ccna.com`; DNS CNAME web -> www |
| DNS > Resource Records > <name> > CNAME Records > <value> | DNS record value | (appears only when configured) | `www.ccna.com` ← DNS CNAME web -> www | DNS CNAME web -> www |
| DNS > Resource Records > <name> > A Records > <value> | DNS record value | (appears only when configured) | `10.1.1.20` ← DNS A record `www.ccna.com` | DNS A record `www.ccna.com` |
| Email Server > Users > <user> > User Name | User name | (appears only when configured) | `alice` ← Email user alice | Email user alice |
| Email Server > Users > <user> > User Password | Password | (appears only when configured) | `pw` ← Email user alice | Email user alice |
