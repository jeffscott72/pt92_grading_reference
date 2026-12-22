# Packet Tracer 9.2 Gradable Items: Codes and Reference

Companion to **[PT92_Custom_PKA_Lab_Guide.md](PT92_Custom_PKA_Lab_Guide.md)**. Use it to read the values in the Activity Wizard's
assessment tree and in Check Results. All values were observed in Packet Tracer 9.2 by running the command shown and reading the item.

## Reading item paths

- Items are written as paths: `Ports > <port> > Native VLAN`. In the Activity Wizard the same path is a branch of the device's tree.
- `<port>` = any interface, `<line>` = a VTY line number, `<…>` = one entry of a list (a VLAN, pool, ACL, user, HSRP group).
- `0` / `1` flags mean off / on unless the table says otherwise.
- Times are in **milliseconds**: `exec-timeout 5 0` = `300000`, `exec-timeout 7 0` = `420000`, default (10 min) = `600000`.
- Many items **appear only when configured**: port security, EtherChannel, HSRP, ACLs, local users, cables.

---

## Accepting more than one answer

In the Activity Wizard's Assessment Items tab, an item's value can be replaced by a variable or a pattern. Tested in graded files:

| Type this as the value | Accepts | Good for |
|---|---|---|
| `[[name]]`, an "Entire Range" variable made in the Variable Manager | any value in the variable's pool | any free host address in a subnet |
| `{{RegEx:^(?!\s*$).+}}` | any text that isn't blank | descriptions and banners |
| `{{RegExMatch:^192\.168\.1\.(5\|6)$}}` | any value that matches the pattern | a short list of allowed values |

- Without one of these, the match is exact, and names are case-sensitive.
- Leave true/false items at `0` or `1`. An expected `5` didn't match `1`.
- Seed variables give each student a different version: new values on every open of the original file, kept once the student saves. The saved copy grades against that student's values (tested 2026-12-22). Random variables do the same. Element Position variables never change; positions start at 0.
- **A variable can also choose a cable fault:** Initial Network > Initial Network Setup > Cable Connections > `Cable Fault`. To move one fault between two cables, tie two string variables to one seed, over the pools `None;CopperOpen` and `CopperOpen;None`.
- **Empty the Keyword box and click Filter before you save.** Saving while the Assessment Tree is filtered dropped ticked items: a 10-item activity became 8.

## Names in the wizard and in these files

The wizard and Check Results show friendlier names than the paths used here. Common ones:

| Path here | Shown as |
|---|---|
| `Ports > <port> > NAT` | NAT Mode |
| `DHCP Snooping > MAC Address` | MAC Address Verified |
| `Access Class In` | Access Control In |
| `Exec-timeout` | Terminal Line timed out |
| `Auth Port-Control Auto` | Authentication Port-Control Auto |

Some items appear twice, with one copy labeled `(deprecated)` by Packet Tracer (server DHCP pools, for example). Prefer the other copy; we haven't compared how they grade.

## Switch ports

| Item | Values |
|---|---|
| `Ports > <port> > Port Mode` | `0` trunk, `1` access (default) |
| `Ports > <port> > Dynamic Mode` (DTP) | `0` dynamic desirable, `1` dynamic auto, `2` trunk, `3` access. Note: `switchport mode trunk` sets Port Mode `0` **and** Dynamic Mode `2` |
| `Ports > <port> > Access VLAN` / `Native VLAN` | VLAN number (default `1`) |
| `Ports > <port> > Trunk VLANs > <range>` | allowed VLANs, one entry per range (default `1-1005`) |
| `Ports > <port> > Power` | `1` no shutdown, `0` shutdown |
| `Ports > <port> > PortFast` | `0` off, `1` portfast, `2` portfast trunk |
| `VLANS > <VLAN> > VLAN Name` | text |

### EtherChannel

| Item | Values |
|---|---|
| `Ports > <port> > Channel Group` | group number |
| `Ports > <port> > Channel mode` | `1` active (LACP), `2` auto (PAgP), `3` desirable (PAgP), `4` on, `5` passive (LACP) |
| `Ports > <port> > Channel protocol` | `0` unless `channel-protocol` is typed (`1` lacp, `2` pagp), so LACP, PAgP and `on` all show `0` by default |
| `Ports > Port-channel<n> > …` | the port-channel interface has its own Port Mode, Native VLAN and so on: grade both the member ports and the port-channel if both matter |

### Port security

| Item | Values |
|---|---|
| `Ports > <port> > Port Security > Enabled` | `1` |
| `… > Max Secure Mac` | number (default `1`) |
| `… > Violation` | `0` shutdown (default), `1` protect, `2` restrict |
| `… > Sticky Enabled` | `0` / `1` |
| `… > Sticky MAC > <MAC>` | **only appears after the PC sends traffic**. See the guide's traps table. |
| `… > MAC > <MAC>` | a statically configured secure MAC |
| `… > Aging Time` | minutes |

### Spanning tree

| Item | Values |
|---|---|
| `STP > RSTP` | `0` PVST, `1` rapid-PVST (C9200L default) |
| `STP > VLAN > <VLAN> > Priority` | `4096`, `24576` (root primary), `28672` (root secondary) … |
| `STP > PortFast Default` / `BPDU Guard Default` | `0` / `1` |

## Device management and security

| Item | Values |
|---|---|
| `Host Name` | text |
| `Enable Secret` | hash, e.g. `$1$mERr$…`. The same password always gives the same hash, so it grades correctly. |
| `Enable Password` | as stored: a type-7 string such as `0822455D0A16` after `service password-encryption` |
| `Service Password Encryption` | `0` / `1` |
| `Security Password Min-Length` | number |
| `User Names > <user>` | `name hash` for `username … secret`, `name password` for `username … password` |
| `Banner motd` | the banner text. A blank expected value accepted any text in testing. |
| `Console Line > Password` / `Exec-timeout` / `Login` | text / ms / see Login codes |
| `VTY Lines > <line> > Login` | `0` no login, `1` login (line password), `2` login local |
| `VTY Lines > <line> > Transport Input` | `0` none, `1` telnet, `2` ssh, `2147483647` all (default) |
| `VTY Lines > <line> > Exec-timeout` | ms |
| `Login Options > Blocking > Enabled / Duration / Attempts / Period` | `login block-for D attempts A within P` gives `1`, D, A, P |
| `Security > Modulus Bits` | RSA key size, e.g. `2048` |
| `SSH Server > SSH Server Version` | `1` / `2` |
| `DNS > IP Domain Lookup` | `0` after `no ip domain lookup` |
| `IP Domain Name` and `DNS > IP Domain Name` | text. Both paths exist; activities have graded either. |
| `Routes > IP Default-gateway` | switch default gateway |
| `Startup Config` | **number of lines** saved by `copy running-config startup-config`; `0` = never saved. Graded with some tolerance (91 passed against 93). |
| `IOS Configuration > Running Configuration > LINES > <line>` | every running-config line, if you'd rather grade a line of config directly |

## Routing and services

| Item | Values |
|---|---|
| `Ports > <port> > IP Address` / `Subnet Mask` | dotted decimal |
| `Ports > <port> > Link Local` | e.g. `FE80::1` |
| `Ports > <port> > Ipv6 Addresses > <addr> > IP Address` / `Prefix` / `Type` | Type: `0` global unicast, `1` anycast, `2` EUI-64 |
| `Ports > <port>.<n> > 802.1Q > VLAN ID` | router-on-a-stick subinterface VLAN. `encapsulation dot1Q 99 native` writes `Native VLAN = 99` on **every** subinterface of that port |
| `Ports > <port> > Hot Standby > <group> > Virtual IP` / `Priority` / `Preempt` | HSRP: priority default `100`, preempt `0` / `1` |
| `Routes > Static RoutesV2 > <route>` | `network-prefixlen-nexthop-0-AD`, e.g. `0.0.0.0-0-10.1.1.2-0-1` for `ip route 0.0.0.0 0.0.0.0 10.1.1.2`. An AD or an exit interface changes the value |
| `Routesv6 > Static RoutesV2 > <route>` | `prefix-len-nexthop-0-AD`, e.g. `::-0-2001:DB8:21::1-0-1`. Only prefix, length and next hop are compared: the AD isn't, and a next hop typed for an exit interface passes. To require them, grade the `IOS Configuration > Running Configuration > LINES > ipv6 route …` line, which must match whole |
| `OSPF > <process> > Router ID` / `Networks > <statement>` / `Passive Interface > <if>` / `Default Information` | text / `network wildcard area` (e.g. `64.100.1.0 0.0.0.3 0`) / `0` or `1` / `1` = `default-information originate` |
| `Ports > <port> > OSPF Cost` / `OSPF Hello Interval` / `OSPF Dead Interval` | numbers; cost is the computed value, so `bandwidth` changes it too |
| `DHCP > Pools > <pool> > Default Gateway` / `DNS Server` / `Start IP address` | addresses |
| `DHCP > Excluded Addresses > <range>` | `first last` |
| `Ports > <port> > NAT` | `0` none, `1` inside, `2` outside |
| `ACL > <name or number>` | the whole ACL as text, one statement per line, in order; a `remark` is part of the text |
| `Ports > <port> > Access-group In` / `Out`, `VTY Lines > <line> > Access Class In` | the ACL name or number |
| `NAT > Pools > <pool>` / `Inside Source List > <acl>` / `Inside Source Static > <entry>` | `first-last` / the pool name or the interface name / `inside outside` |

**How routing and security items compare** (tested in graded activities):

- **List entries match by value, not position.** Static routes, OSPF network statements, ACLs and NAT rules are found wherever
  they are, so order and extra entries don't matter. The value must match exactly.
- **Packet Tracer normalises some input:** `area 0.0.0.0` = `area 0`, `eq 80` = `eq www`, host bits in an ACL address are cleared,
  extra spaces in a running-config line are ignored.
- **But not these:** a different OSPF process ID fails every OSPF item; an interface address with a `0.0.0.0` wildcard isn't the
  network statement; ACL statements in another order, an added `remark` or `deny any`, or a named ACL in another letter case fail;
  a static route with an AD or exit interface fails; subinterface `.100` isn't `.10` even with the right VLAN; naming a VLAN fails a
  default `VLAN0010` name.
- **Some settings have no item of their own.** `overload` isn't stored in the NAT section, so a pool with or without it grades the same.
  To require PAT, grade the running-config line (`IOS Configuration > Running Configuration > LINES > ip nat inside source list 1 pool P overload`).
  Setting only `ip ospf hello-interval` leaves the dead interval at `40`.

### More router and switch items (graded 2026-12-22)

| Item | Values |
|---|---|
| 802.1X: `Dot1x System-Auth-Control`, `Auth Port-Control Auto`, `Dot1x Pae Authenticator` | `1` on. 2960 only: the C9200L, 3560, 3650 and IE-3400 reject the commands |
| `DHCP Snooping > MAC Address` | `1` default, `0` after `no ip dhcp snooping verify mac-address` |
| DHCPv6 `Prefix Delegations > <prefix>` | DUID and lifetimes. `lifetime 3600 1800` stores Preferred `3600`, Valid `1800` |
| DHCPv6 `Prefix Delegation Pool > <pool>` | the other way round: `lifetime 7200 3600` stores Valid `7200`, Preferred `3600` |
| `Ports > <port> > Hold Queue`, `Service Policy Input` | the number, the policy name |
| Frame Relay subinterface `Type`, `DLCI` | `1` point-to-point, `0` multipoint; the DLCI number |
| `Dot11 Configuration > SSID Configurations > <SSID>` | SSID, WPA key management, EAP method and list, key in plain text, guest mode |

### VPN, SNMP, syslog, NTP and QoS (graded 2026-12-22, PT8200 and C9200L)

| Topic | Items | Values |
|---|---|---|
| GRE | `Ports > Tunnel0 > Source` / `Destination` / `Mode` | interface name / address / `gre ip`. **Note:** the tunnel shows up/up even when the far end is wrong, so check it with a ping |
| IPsec phase 1 | `IKE > Crypto ISAKMP Policy > <n> > …` | encryption as typed (`aes 256`), `SHA` or `Md5`, `PreShare Key`, group `1` `2` `5`, lifetime |
| | `IKE > Crypto ISAKMP Key Address Pairs > <key>` | peer address |
| IPsec phase 2 | `IKE > Crypto Transform Sets > <name> > ESP Encryption Transform` | `4` esp-aes, `1` aes 128, `2` aes 192, `3` aes 256, `5` des, `6` 3des. **Note:** the match is exact: `esp-aes 128` doesn't match `esp-aes`, so give students the exact command |
| | `… > ESP Authentication Transform` | `1` MD5, `2` SHA |
| Crypto map | `IKE > Crypto Map Sets > …`, `Ports > <port> > Crypto Map` | number, peer, transform set, ACL; map name. **Note:** with two entries in one map, the first can't score, so tick the running-config lines. After editing a transform set, students must type `set transform-set` in the map again; until then the old one stays in use |
| SNMP | `SNMP > SNMP Communities > <name>` | `0` RO, `1` RW |
| | `SNMP > Trap Receivers > …` | receiver address (C9200L only) |
| Syslog | `Trap Debug` | level `0` to `7`, `6` default. **Note:** with several `logging host` lines, tick the running-config lines; the host items share one name and only the last is compared |
| NTP | `NTP > NTP Server Information > Address0` / `Key0`, `NTP Authenticate` | address / key number, `1` on. **Note:** a second `ntp server` replaces the first. For several trusted keys, tick the running-config lines; the key items share one name |
| QoS | `Class Maps > … > Statements`, `Policy Maps > … > Priority` / `Bandwidth` | match text, kb/s. **Note:** don't name a class `C`: `class C` is read as `class-default` |

- `set pfs`, SNMP location, match-any or match-all, `set`, `shape` and percentages have no item. Tick the running-config lines.
- DH group 14 and up aren't supported.
- The crypto map stores only the ACL number. Tick the ACL too.

## Hosts: PC, Laptop, Server, TabletPC

| Item | Values |
|---|---|
| `Ports > <port> > IP Address` / `Subnet Mask` | |
| `Ports > <port> > DHCP client enable` | `1` DHCP, `0` static (wireless ports default to `1`) |
| `Default Gateway` / `DNS Server` | device-wide (one each per device, even on a two-NIC server) |
| `Default Gateway IPv6` | |
| `Ports > <port> > Link Local` | set only in Desktop > IP Configuration |

- `ipv6config` writes its gateway into the IPv4 `Default Gateway` too. Have students run `ipconfig` last.
- A Server-PT's second NIC (`PT-HOST-NM-1CFE`) can only be added with the server powered off. It creates `FastEthernet1`.

### Printer, smartphone, TV, PLC and HMI (2026-12-22)

All five were graded with right and wrong answers.

| Device | Worth ticking | Watch for |
|---|---|---|
| Printer | IP, mask, gateway, DNS, IPv6 address and prefix, cable | `ipv6config` run last overwrites the IPv4 `Default Gateway`; long and short IPv6 forms both pass |
| Smartphone | `Wireless > SSID`, `Security Mode > …`, IP address and mask on `Wireless0`, gateway | SSID and passphrase must match exactly; leave `DNS Server` unticked with static addressing: it graded one entry behind, so try it once by hand; leave the `3G/4G Cell1` address unticked: it can't be typed in; `Cellular Provider Name` passes untouched |
| TV | `Power` (`1` on, `0` off), coaxial cable (`Type` `6`) | no channel or picture item |
| PLC, HMI | IP, mask, cable, `Power`, `Custom Variables > <name>` | no gateway or DNS item, and no item for ladder logic or the HMI screen; an LED lit by ladder logic goes back to `0` when the file is saved, so don't tick it; grade ladder logic with a code test with **Dynamic Checking** ticked (below), or have the program set a custom variable and tick that (case-sensitive) |

A wrong switch port fails only `Connects to …`; a crossover cable instead of straight-through fails only `Type`.
On the printer, tick `Ipv6 Addresses > Ipv6 Address1`, not the deprecated `Ipv6 Address > <address>` copies.

**Smartphone files:** Wi-Fi, IP address, mask and gateway typed in the phone's window were kept and graded Correct after saving and reopening.
The static `DNS Server` item was Incorrect even though the window showed the right address (it graded one entry behind). I entered it with an automation tool, so try it by hand before relying on it.
The phone has no static setting for its `3G/4G Cell1` address. Settings made through Packet Tracer's remote control interface (IPC) can be lost on saving.

**Ladder logic:** an LED lit by a ladder program read `level` `1023` while the activity was open, and `0` after the file was saved and reopened. Don't rely on it for submitted files.
Use a code test on the PLC instead, with **Dynamic Checking** ticked. It can read the program itself, which is kept in the saved file. This one passes only if a rung uses a timer:

```js
function _doCodeTest()
{
    return JSON.stringify(currentLadderLogic.ladder).indexOf("timer") > 0;
}
```

It was graded with sample programs loaded by a script, so try it once with a program downloaded from the Ladder Logic Editor. `digitalRead(n)` reads inputs only, so it can't check what the PLC switches on.

### Server services

| Item | Values |
|---|---|
| `DHCP Server List > DHCP Server (<port>) > DHCP Enable` | `1` on |
| `… > Pools > <pool> > Default Gateway` / `DNS Server` / `Start IP address` / `Subnet mask` / `Max Users` | as typed |
| `DNS > DNS Enable` | `1` on |
| `DNS > Resource Records > <name> > A Records > <address>` / `CNAME Records > <target>` / `NS Records > <server>` | the address / target / server |
| `FTP > User Accounts > <user> > User Password` / `User Permission` | plain text / letters `R W D N L` |
| `ACS > ACS Enabled` | `1` on (AAA service; default `0`) |
| `ACS > Client Records > <client IP>::R` (or `::T`) `> Client Name` / `Secret String` / `Server Type` | `R`/`1` RADIUS, `T`/`0` TACACS+; secret in plain text |
| `ACS > User Setup > <user> > User Password` | plain text |
| `Email Server > Domain Name`, `Email Server > Users > <user> > User Password` | as typed |
| `NTP > Authentication` / `Key` / `Password` | `1` on / key number / plain text |
| `HTTP > HTTP Enable`, `HTTPS > HTTPS Enable`, `FTP > FTP Enable`, `TFTP > TFTP Enable`, `SYSLOG Server > Service` | `1` on (all on by default) |
| `TFTP > ServerFiles > <file>` | `tftp:/<name>`: a config copied to the server |

How they compare (tested in a graded activity):

- **Names are case-sensitive, except DNS record names.** A DHCP pool name, FTP user, AAA client name or email domain in a different case
  failed; `WWW.LAB.COM` matched an A record for `www.lab.com`. A CNAME **target** in capitals failed, and a trailing dot on a record name failed.
- **The pool name is in the item path,** so a pool named differently fails every item in it, even with the right addresses.
- **An AAA client is identified by its IP and type.** Adding it as TACACS+ instead of RADIUS failed its name, type and secret.
- **Secrets and passwords are compared exactly**, case included.
- DHCP excluded addresses have no item on a server. DHCPv6 and IoE registration weren't tested.

### IP phones and voice

Call Manager Express runs on the **PT8200, 2811 and IR1101** (the IR8340 takes only `telephony-service` settings; the ISR4321/4331, 1841, 1941, 2901, 2911 and Router-PT reject it).

| Item | Values |
|---|---|
| `Call Manager Express > Telephony Service > Maximum Directory Number` / `Maximum EPhone Number` | `max-dn` / `max-ephones` |
| `… > Telephony Service > Source IP` / `Source Port` | `ip source-address <ip> port <port>` (PT rejects it without `port`) |
| `… > Telephony Service > Auto Assign Commands > 1-5` | `auto assign 1 to 5`: the range is the item name |
| `… > EPhone Directories > <dn tag> > Directory Line Number` | the `number` under `ephone-dn <tag>` |
| `… > EPhones > <tag> > MAC Address` | stored in capitals, so case doesn't matter |
| `… > EPhones > <tag> > Buttons > 1 > <dn tag> > Directory Line Number` | the number on the button (`button 1:<dn tag>`) |
| `… > Dial Peers > <tag> > Destination Pattern` / `Session Target` | `2...` / the target IP |
| Switch `Ports > <port> > Voice Vlan` | voice VLAN number (`0` = none) |
| Router or server DHCP pool `TFTP Server` | option 150 |
| 7960 `Ports > Switch > Power` | `1` when powered (adapter or PoE) |

How they compare (tested in a graded activity): every setting is its own item, and the tag numbers (`ephone-dn`, `ephone`, `dial-peer voice`) and the auto-assign range are in the paths, so a different tag or range fails.
The order the DNs are created in doesn't matter. Phones that register through `auto assign` add their own `EPhones` entries in boot order, so check DNs rather than an auto-registered ephone's MAC.
No item records a call, so "make a call" needs a screenshot or a lab question.

### IoT devices

Every IoT thing (Fan, Door, Webcam, sensors and so on) has the same registration items. Check Results shows them as:

| Item | Values |
|---|---|
| `IoT Server` | `0` none, `1` Home Gateway, `2` Remote Server |
| `IoT Server Address` / `IoT Server Username` / `IoT Server Password` | as typed for Remote Server; `192.168.25.1` and `admin` / `admin` for Home Gateway, **only while connected** |
| `IoT Server Connection Status` | `1` only when registration succeeded (a wrong password stays `0`) |
| `Custom Device Properties > <name>` | the device state: Fan `state` `0` off / `1` low / `2` high; Webcam `state` `0` / `1`; Door `door state` `0` closed / `1` open |
| Server-PT `IoT Server > IoT Enable` | `1` when Services > IoT is On |

The Home Gateway (DLC100) has the home wireless router's items (SSID, security codes as in "Wireless" below, LAN `192.168.25.1`, DHCP pool) but **no list of registered devices**; check registration on each thing.
A thing's own wireless settings (SSID, WPA2 key) have no item: grade the connection status instead.

How they grade (tested in an Activity Wizard activity with correct and wrong copies):

- Registration mode, address, username, password and connection status all graded as expected. Turning the server's IoT service Off failed each Remote Server thing's connection status as well.
- Fan and Webcam states graded correctly after save and reopen.
- **The Door can't be graded open or closed.** It is drawn closed every time the file opens, and its `door state` kept the answer's value even after a student closed it.
- Switching a thing from Home Gateway to Remote Server without connecting failed only `IoT Server`; the other items kept the gateway's values.
- The thermostat's temperature changes on its own; don't grade it.

### IoT programming (SBC and MCU code)

Program code and IoT server rules are **not items**. A program can be graded three ways:

| Method | How | What the grader sees |
|---|---|---|
| A value the program sets | The program calls `setDeviceProperty(getName(), "<name>", "<value>")` (`from physical import *`). This adds `<device> > Custom Device Properties > <name>`. | The value saved in the file. It stays even if the program later crashes. |
| A code test | Activity Wizard > Answer Network > **Code Testing**: device, application, a condition (Basic: `digitalRead(n)`, `analogRead(n)`, `HIGH`, `LOW`, device variables, compared with less/equal/greater; or Scripting: a Python `_doCodeTest()` returning True/False) and triggers. Tick `CodeTesting > Test Case <n>` in the Assessment Tree. | **Only with the Dynamic Checking trigger ticked.** With just the default Check Results trigger, the grader scored the test wrong on an exact answer. |
| The program's printed output | Not an item. Over IPC, the device's `getSerialOutputs` returns what the program printed. | Usable by a custom script. |

Tested in an Activity Wizard activity with an SBC Python program:

- A ticked code test counts as one item in Check Results, the Completion line and the grader.
- A Scripting-mode test runs **inside the student's running program**. Imports inside `_doCodeTest()` fail; use the program's own imports.
- The program restarts by itself when the file opens, with the **last-run** code. Code fixed in the editor but not run before saving still ran the old code.
- A program that crashed didn't restart, so its code test failed. Its `setDeviceProperty` value from an earlier run still passed.
- If the initial network was copied from the answer, the starter already holds the right `setDeviceProperty` value and scored 100%.

### ASA firewalls

The 5506-X, 5505 and ISA-3000 store most of their settings as items:

| Item | Set by |
|---|---|
| `Ports > <port> > NameIf` / `Security Level` / `IP Address` | `nameif`, `security-level` (`-1` when unset), `ip address` |
| `Routes > Static Routes > 0.0.0.0-0-<port>-0` | `route outside 0.0.0.0 0.0.0.0 <next hop>`: **the next hop isn't in the item** |
| `Asa Object List > <name> > Address` / `Nat` | `object network <name>` with `subnet`/`host` and `nat (…) dynamic interface` or `static <ip>` |
| `ACL > <name>` | all `access-list <name> extended …` statements, in order; `eq 80` is stored as `eq www` |
| `Ports > <port> > Access-group In`, `Access-Group List > <n>` | `access-group <acl> in interface <nameif>` |
| `User Names > <user>` | `username … password …` (hashed; a different password fails) |
| `AAA > Authentication > Authentication SSH` | `aaa authentication ssh console LOCAL` (`1`) |
| `Management Access List > <n>` / `Ssh Timeout` / `Telnet Timeout` | `ssh …`, `telnet …` lines (numbered telnet first, then ssh), and the timeouts |
| `DHCP Server List > DHCP Server (<nameif>) > …` | `dhcpd address`, `dhcpd dns`, `dhcpd enable` |
| 5505 `Ports > Ethernet0/<n> > Access VLAN` | `switchport access vlan` |

**No item of their own:** `enable password`, `inspect …` lines, `dhcpd option 3`, `banner motd`.
They appear only as saved startup-config lines (`IOS Configuration > Startup Configuration > LINES`) after `write memory`. The running-config has no line items on an ASA.

How they compare (tested in a graded activity):

- Wrong security levels, interface names (case too), object names, ACL order, DHCP ranges and access-group interfaces all failed as expected.
- A default route to the wrong next hop **passed**. Grade the saved `route` line or a connectivity test instead.
- Typing ssh and telnet lines in another order didn't matter.
- **5505:** changing the inside address while the factory DHCP pool is enabled silently sets it to `0.0.0.0`; students should run `no dhcpd enable inside` first.

### ASA VPN and WebVPN (graded 2026-12-22)

| Item | Values |
|---|---|
| `IKE > Crypto IKEv1 Policy > <n> > …` | `PreShare Key`, `SHA` or `Md5`, group `1` `2` `5`, lifetime; encryption `aes` for every AES key size |
| `IKE > Tunnel Group > <peer> > Type` / `Ipsec Attribute Key` | `ipsec-l2l` / the key. **Note:** leave `General Attribute Policy` unticked; it can crash Packet Tracer (below) |
| `IKE > Crypto Transform Sets > …`, `IKE > Crypto Map Sets > …` | as on routers; `Ports > Port` is the nameif. **Note:** use `esp-aes`; `esp-aes-192` and `esp-aes-256` sets are lost when the file is saved and reopened |
| `Ports > <port> > Crypto Map` / `IKEv1 Enable` | map name / `1` |
| `Asa Object List > $webvpn$ > … > Interface` | the nameif WebVPN is enabled on |
| `Webvpn User Policy > … > Webvpn User URL list` / `Webvpn User URL` | bookmark name / address. **Note:** with two group policies ticked, the first can't score, so tick the saved lines |
| `Clientless Settings > Users > <user> > Group Policy` | policy name |

- **Don't tick `IKE > Tunnel Group > <name> > General Attribute Policy`.** If a student creates the tunnel group but leaves out `default-group-policy`, Packet Tracer 9.2 crashes when the saved file is opened, though not while they type. Tick the saved startup-config line instead.
- Bookmarks have no command. Students add them on the ASA's Config tab.
- **Signing in to the WebVPN portal can't be graded.** It works from a PC's Web Browser (portal, bookmark and logout), but changes no item, and the ASA has no `show vpn-sessiondb`. Grade the configuration and ask for a screenshot of the portal.

## Wireless

Same codes on laptops/PCs, the Linksys and home wireless routers, the WLCs and the autonomous access points:

| `Authen Type` | Meaning |
|---|---|
| `0` | Disabled / open |
| `1` | WEP |
| `2` | WPA Personal (WPA-PSK) |
| `3` | WPA Enterprise |
| `4` | WPA2 Personal (WPA2-PSK) |
| `5` | WPA2 Enterprise |

| `Encryption Type` | Meaning |
|---|---|
| `0` | none |
| `1` / `2` | WEP 64-bit / 128-bit |
| `3` | TKIP |
| `4` | AES |

Other wireless items: `Wireless > SSID`, `… > PassPhrase`, `… > User Id` / `Password` (WPA/WPA2 Enterprise),
router `Wireless > SSID BroadCast`, MAC filter mode and list.

**Can't be graded:** a laptop's 802.1X selection, the router's network mode, radio band, channel and channel width,
and the Linksys WRT300N's `RADIUS Server IP` (stays empty even after saving). Access points, by contrast, do store their channel.

**Wireless LAN controllers** (WLC-3504, WLC-2504, WLC-PT), configured only through the https web page:
each WLAN is `CAPWAP Wireless > Wireless LANs > <profile name> > …` with `SSID`, `Enabled` (`1`/`0`), `VLAN` (`0` = management interface),
`Security Mode > Authen Type` / `Encryption Type` / `PassPhrase` / `Radius Server Address`.
Also gradable: AP groups (`AP Groups > <group> > WLANs > <profile>`), RADIUS servers (`Security > RADIUS Servers > 1 > Address / Port / Secret`),
interfaces (`Ports > management` and dynamic interfaces with `IP Address`, `VLAN Identifier`, `Port Gateway`, `DHCP Server IP`),
the internal DHCP server, and SNMP communities and traps. Joined APs appear under `AP Groups > <group> > Access Points` only while the simulation runs.
See [WLC_gradable_items.md](devices/WLC_gradable_items.md).

**Lightweight APs** (LAP-PT, 3702i) have nothing of their own to grade: their WLANs come from the WLC.
Their DHCP address and associated clients appear only while the simulation runs. See [LAP_gradable_items.md](devices/LAP_gradable_items.md).

**Autonomous access points** (AccessPoint-PT, -A, -N, -AC): `Wireless > SSID`, `SSID BroadCast`, `Security Mode > Authen Type`
(`0`, `1` WEP, `2` WPA-PSK, `4` WPA2-PSK), `Encryption Type`, `PassPhrase`, `WEP Key`, `Coverage Range` (meters),
`2.4Ghz Channel` / `5Ghz Channel` (the channel number; `0` = no radio for that band), and `Ports > Port 1 > Power` (radio on/off).
The authentication change only sticks once the key is entered: a WEP key needs **Return**. See [AccessPoint_gradable_items.md](devices/AccessPoint_gradable_items.md).

**Home wireless router:** `Internet Connection` `0` DHCP, `1` PPPoE, `2` static. `Ports > Internet > DHCP client enable`.
LAN DHCP under `DHCP Server > Pools > <pool> > …`.

## Cabling and Physical Mode

Cable items appear on **both** ends while a cable is connected:
`Ports > <port> > Link to <far device> > Type` and `> Connects to <far port>`.

| Cable `Type` | Cable |
|---|---|
| `0 0` | copper straight-through |
| `0 1` | copper crossover |
| `0 2` | console (rollover) |
| `1` | fiber |
| `2` | serial (`Is DCE` = `1` on the DCE end) |
| `8` | USB console |

| Item | Values |
|---|---|
| `Power` | `1` on, `0` off: the device's power switch, changed only in the Physical view |
| `Physical Location` | comma path to where the device sits, e.g. `…,Main Wiring Closet,Rack`. A blank expected value accepted anywhere except the shelf. |

Packet Tracer lets any cable join any two ports, so `Type` records what the student picked even when it can't work.

| Item | Values |
|---|---|
| `Ports > <port> > Link to <far device> > Cable Fault` | `None` = healthy (default). `CopperOpen`, `FiberBreak`: link down. `TwoPair`: 100 Mb/s on auto, down if speed is forced to 1000. `OverLengthCopper`: link up, but frames drop. **Note:** it needs a preference turned on and devices over 100 m apart (below), and CRC errors rise only on the PT8200 and C9200L |

`Cable Fault` is on every router and switch model, and on wired end devices (PC, laptop, server, printer, IP phone, access point, WLC, ASA), once a cable is connected (graded 2026-12-22 on the PT8200 and C9200L):

- Set the starting fault in Activity Wizard > Initial Network Setup > Cable Connections, and leave the answer as `None`. The student fixes it by deleting the cable and drawing a new one.
- The match is exact and case-sensitive. A different fault, or no cable at all, is Incorrect.
- Tick `Cable Fault` itself. `Type` and `Connects to` stay Correct on a faulty cable.
- `OverLengthCopper` needs Preferences > Interface > Enable Cable Length Effects on, and devices more than 100 m apart in the Physical view. The preference is saved in the file, so turn it on before saving.
  With it on, a healthy cable over 100 m goes down, so the fix is a new cable **and** devices within 100 m. The CRC counters rise only on the C9200L and PT8200; other models we tried just drop pings.
- Students can diagnose faults on the C9200L with `test cable-diagnostics tdr interface <port>`, then `show cable-diagnostics tdr interface <port>`, and fiber with `show interfaces transceiver`.
- Packet Tracer's help (Activity Wizard > Initial Network Setup > Faulty Cables, `activityWizard_initialNetwork.htm#Faulty-Cables`) says the fault can't be scored separately from the connection. Our graded files show it can.
- One faulty cable fails the item on both ends. Tick one end if it should cost one item.

## Connectivity tests

| Setting | Values |
|---|---|
| Source | the PDUs (Simple or Complex) in the answer network's **first scenario** |
| Test Condition | `Do Not Test` (not counted), `Successful`, `Fail` |
| Points | per test, default `1` |

Tested in a graded activity:

- Tests run when the student clicks Check Results and are counted there with the items; the Completion line leaves them out.
- The answer network's PDUs are used. The student deleting their own PDUs changed nothing.
- Tests caught an ACL that was defined but not applied, and an interface left shut down, which the items didn't.
  They also passed working alternatives (a different ACL, a default route) that failed the items.
- A `Fail` test passed whenever the path was broken for any reason.
- Router static route items include the next hop; ASA route items don't.

## Port Type codes

`Ports > <port> > Port Type` is the port's media, whatever its name:

| Code | Media | Code | Media |
|---|---|---|---|
| 3 | copper FastEthernet | 16 | Port-channel |
| 4 | copper GigabitEthernet | 17 | VLAN interface (SVI) |
| **5** | **fiber FastEthernet** | 12 / 13 / 24 / 46 | host wireless (2.4 GHz / Linksys N / 802.11a / 802.11ac) |
| **6** | **fiber GigabitEthernet** | 19 | RS-232 console |
| 7 | serial | 44 | USB console |

A port becomes fiber when a fiber SFP is inserted: GLC-LH-SMD on C9200L and 3650 uplinks; on an ISR4331 combo port,
GLC-LH-SMD **plus** `media-type sfp`; rugged SFPs (GLC-SX-MM-RGD) on the IE-3400. A fiber port loses its speed and duplex items.

---

## Per-device files

Each file in [`devices/`](devices/) lists every gradable item for one model: what it represents, its default, each value seen
and the command that produced it. The `.csv` has the same data for sorting and filtering.

| Category | Models |
|---|---|
| Routers | [PT8200](devices/PT8200_gradable_items.md), [ISR4321](devices/ISR4321_gradable_items.md), [ISR4331](devices/ISR4331_gradable_items.md), [1841](devices/1841_gradable_items.md), [1941](devices/1941_gradable_items.md), [2620XM](devices/2620XM_gradable_items.md), [2621XM](devices/2621XM_gradable_items.md), [2811](devices/2811_gradable_items.md), [2901](devices/2901_gradable_items.md), [2911](devices/2911_gradable_items.md), [Router-PT](devices/Router-PT_gradable_items.md) |
| Industrial and branch routers | [IR1101](devices/IR1101_gradable_items.md), [IR8340](devices/IR8340_gradable_items.md), [819HG-4G-IOX](devices/819HG-4G-IOX_gradable_items.md), [819HGW](devices/819HGW_gradable_items.md), [829](devices/829_gradable_items.md), [CGR1240](devices/CGR1240_gradable_items.md) |
| Switches | [C9200L-24T-4G-E](devices/C9200L-24T-4G-E_gradable_items.md), [2960-24TT](devices/2960-24TT_gradable_items.md), [2950-24](devices/2950-24_gradable_items.md), [2950T-24](devices/2950T-24_gradable_items.md), [3560-24PS](devices/3560-24PS_gradable_items.md), [3650-24PS](devices/3650-24PS_gradable_items.md), [Switch-PT](devices/Switch-PT_gradable_items.md) |
| Industrial switches | [IE-2000](devices/IE-2000_gradable_items.md), [IE-3400](devices/IE-3400_gradable_items.md), [IE-9320](devices/IE-9320_gradable_items.md) |
| Hosts | [PC](devices/PC_gradable_items.md), [Laptop](devices/Laptop_gradable_items.md), [Server](devices/Server_gradable_items.md), [TabletPC](devices/TabletPC-PT_gradable_items.md) |
| Other end devices (item lists with defaults) | [Printer](devices/Printer-PT_gradable_items.csv), [Wired End Device](devices/WiredEndDevice-PT_gradable_items.csv), [Wireless End Device](devices/WirelessEndDevice-PT_gradable_items.csv), [Smartphone](devices/SMARTPHONE-PT_gradable_items.csv), [TV](devices/TV-PT_gradable_items.csv), [PLC](devices/PLC-PT_gradable_items.csv), [HMI](devices/HMI-PT_gradable_items.csv) |
| Wireless infrastructure | [WLCs](devices/WLC_gradable_items.md) (3504, 2504, PT), [lightweight APs](devices/LAP_gradable_items.md) (LAP-PT, 3702i), [access points](devices/AccessPoint_gradable_items.md) (AccessPoint-PT, -A, -N, -AC), and [HomeRouter-PT-AC](devices/HomeRouter-PT-AC_gradable_items.csv) (item list with defaults) |

[`router_switch_matrix.md`](router_switch_matrix.md) shows which routers and switches support each section of items.

**Not covered yet:** code tests on an MCU and on Visual programs (SBC Python and PLC JavaScript were tested).
