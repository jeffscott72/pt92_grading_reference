# Wireless LAN controllers (WLC-3504, WLC-2504, WLC-PT): gradable items (PT 9.2)

Full item lists with defaults: `WLC-3504_gradable_items.csv`, `WLC-2504_gradable_items.csv`, `WLC-PT_gradable_items.csv`.
Lightweight APs that join a WLC: [LAP_gradable_items.md](LAP_gradable_items.md).

## How the values were found

- **Defaults:** a new device of each model.
- **Configured values:** the 17 WLC sample networks that ship with Packet Tracer 9.2 (`saves/01 Networking/Wireless/Wireless LAN/WLC` and `saves/01 Networking/SNMP`), read as saved and again after fast-forwarding, so the APs joined and clients associated.
- **Confirmed by changing them:** in a completed Cisco lab, enabling a WLAN and switching its security to WPA2-PSK through the WLC's web page both graded correctly.

**How a WLC is configured:** only through its web page, from a PC on the management network, over **https** (`https://<management IP>`); `http://` doesn't load. The WLC has no CLI (its command line accepts nothing).

## WLANs

Each WLAN appears as `CAPWAP Wireless > Wireless LANs > <WLAN profile name> > …` once it's created. A new WLC has none.

| Item | Meaning | Values seen |
|---|---|---|
| `… > SSID` | The WLAN's SSID (can differ from the profile name) | text |
| `… > Enabled` | WLAN status | `1` enabled, `0` disabled |
| `… > VLAN` | VLAN of the interface the WLAN is mapped to | `0` management (untagged) interface; otherwise the VLAN number, e.g. `10`, `20` |
| `… > Security Mode > Authen Type` | Security mode | `0` open, `1` WEP, `4` WPA2-PSK, `5` WPA2 Enterprise (802.1X with RADIUS). Same code table as the hosts and APs (`2` WPA-PSK, `3` WPA Enterprise). |
| `… > Security Mode > Encryption Type` | Cipher | `1` WEP 64-bit, `4` AES (seen with both WPA2-PSK and WPA2 Enterprise) |
| `… > Security Mode > PassPhrase` | Pre-shared key, plain text | text, e.g. an 8+ character PSK, or the WEP key |
| `… > Security Mode > WEP Key` | Mirrors the same text as `PassPhrase` | text |
| `… > Security Mode > Radius Server Address` | RADIUS server chosen for this WLAN | address, blank when none |
| `… > Security Mode > Radius Shared Secret` | Shared secret for that server (filled on WLC-PT; blank on the 3504/2504, which keep it in the RADIUS server list) | text |
| `… > Central Switching` / `Central Authentication` | Central switching / authentication flags | `1` in the WLC-3504 samples built in its newer GUI, `0` in older samples. Meaning not confirmed (likely FlexConnect local switching/authentication = `0`). Don't grade these without testing. |

## AP groups

| Item | Meaning | Values seen |
|---|---|---|
| `CAPWAP Wireless > AP Groups > <group> > WLANs > <profile>` | WLAN assigned to the AP group; value = profile name | `default-group` always exists; extra groups (e.g. `group2`) appear when created |
| `CAPWAP Wireless > AP Groups > <group> > Access Points > <AP name>` | Lightweight AP joined in the group; value = AP display name | **Blank in a saved file.** Filled only after the APs join the WLC while the simulation runs (one fast-forward was enough). |

## RADIUS servers (WLC-3504 and WLC-2504)

`CAPWAP Wireless > Security > RADIUS Servers > <index> > Address / Port / Secret`, e.g. `1 > Address` = `10.0.0.1`, `1 > Port` = `1645`, `1 > Secret` = the shared secret in plain text. The WLAN then points at the server through `Security Mode > Radius Server Address`.

## Interfaces and addressing

| Item | Meaning |
|---|---|
| `Ports > management > IP Address` / `Subnet Mask` / `Port Gateway` | Management interface address, mask and gateway (set in the startup wizard or Controller > Interfaces) |
| `Ports > Vlan1 > IP Address` / `Subnet Mask` | Holds the same address as the management interface |
| `Ports > management > VLAN Identifier` | Management VLAN tag; `0` untagged |
| `Ports > <dynamic interface> > …` | One entry per dynamic interface, named as created (e.g. `vlan10`): `IP Address`, `Subnet Mask`, `Port Gateway`, `VLAN Identifier` (e.g. `10`), `DHCP Server IP` (the DHCP server clients are relayed to), `Physical Port Number` |
| `Ports > virtual > IP Address` | Virtual interface address, e.g. `192.0.2.1` (`0.0.0.0` on older samples) |
| `Ports > GigabitEthernet1…5 > Link to <device> > …` | Cabling items, as on any device (`Type`, `Connects to <port>`) |
| `Default Gateway` | WLC default gateway |

## Internal DHCP server

`DHCP Server List > DHCP Server > Pools > <pool> > …` (and an identical copy under `DHCP Server List > DHCP > …`):
`Network Address`, `Default Gateway`, `Subnet mask`, `Start IP address`, `Max Users`, `DNS Server`, `TFTP Server`, `WLC Address`, `Domain Name`, and `IPs` (the whole pool as one multi-line text).
`DHCP Enable` is `1` when the internal DHCP server is on.
A new WLC-3504 has a `day0-dhcp-mgmt` pool and a WLC-2504 has a `WebExpressSetup` pool, both on 192.168.1.0/28 for first-time setup. WLC-PT has none.

## SNMP (WLC-3504)

| Item | Meaning | Default |
|---|---|---|
| `SNMP > SNMP Communities > <name>` | Community and its access | `public` = `0`, `private` = `1`, matching Cisco's defaults (public read-only, private read-write) |
| `SNMP > SNMP Trap Configs > Port Status / Config Save / Max Clients Limit Reach / AP Register / User Authentication / Radius Server Not Responding` | Trap on (`1`) or off (`0`) | `1` |
| `SNMP > SNMP Trap Configs > Max Clients Limit Threshold` | Threshold, percent | `90` |
| `SNMP > Trap Receivers > …` | One entry per trap receiver | empty |

WLC-2504 and WLC-PT have only empty `SNMP Communities` and `Trap Receivers` containers.

## Model differences

| | WLC-3504 | WLC-2504 | WLC-PT |
|---|---|---|---|
| Ethernet ports | GigabitEthernet1–5 | GigabitEthernet1–4 | GigabitEthernet0 |
| `management` / `virtual` interfaces | yes | yes | no (`Vlan1` only) |
| RADIUS server list | yes | yes | no; the server and secret are stored per WLAN |
| Day-0 DHCP pool | `day0-dhcp-mgmt` | `WebExpressSetup` | none |
| SNMP trap settings | yes | no | no |

## Grading notes

- Grade WLAN items by their **profile name** path. If students may name the profile differently, the item won't match. Tell them the exact profile name, or grade `SSID` on a profile name you give them.
- `AP Groups > … > Access Points` and the LAPs' addresses exist only while the simulation runs. Packet Tracer grades the live network, so they work in Check Results, but a starter file saved before the APs joined shows them blank.
- `PassPhrase`, `WEP Key` and `Radius Shared Secret` are stored in plain text, so the exact key is graded.
- The WLC's web login itself (admin user and password) isn't a gradable item.
