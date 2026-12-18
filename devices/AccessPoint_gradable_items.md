# Autonomous access points (AccessPoint-PT, -A, -N, -AC): gradable items (PT 9.2)

Full item lists with defaults: `AccessPoint-PT_gradable_items.csv`, `AccessPoint-PT-A_gradable_items.csv`, `AccessPoint-PT-N_gradable_items.csv`, `AccessPoint-PT-AC_gradable_items.csv`.

These are the stand-alone access points: Port 0 is Ethernet, Port 1 is the radio. They're configured on the **Config tab > Port 1** (no CLI). Values were found by changing each setting and reading the tree. All of them survived save and reopen.

| Item | Meaning | Default | Values |
|---|---|---|---|
| `Wireless > SSID` | SSID | `Default` | text |
| `Wireless > SSID BroadCast` | SSID broadcast | `1` | `1` on, `0` hidden. The Config tab has no control for it, so students can't change it there. |
| `Wireless > Security Mode > Authen Type` | Authentication | `0` | `0` Disabled, `1` WEP, `2` WPA-PSK, `4` WPA2-PSK. The AP offers no Enterprise option. |
| `Wireless > Security Mode > Encryption Type` | Cipher | `0` | `1` WEP 40/64-bit, `4` AES (both seen in the GUI; AES is the default for WPA/WPA2-PSK). `2` WEP 104/128-bit and `3` TKIP follow the shared code table but weren't selected on the AP. |
| `Wireless > Security Mode > PassPhrase` | WPA/WPA2 pre-shared key, plain text | empty | text |
| `Wireless > Security Mode > WEP Key` | WEP key, plain text | empty | 10 or 26 hex digits |
| `Wireless > Coverage Range` | Coverage range in meters | `140` (-A `120`, -N `250`) | number |
| `Wireless > 2.4Ghz Channel` | 2.4 GHz channel number | `6` (AccessPoint-PT, -N); `0` on -A and -AC, which have no 2.4 GHz radio | `1`–`11` |
| `Wireless > 5Ghz Channel` | 5 GHz channel number | `112` (-A, -N, -AC); `0` on AccessPoint-PT, which has no 5 GHz radio | `36`–`165` |
| `Ports > Port 1 > Power` / `Port Up` | Radio on (Port Status checkbox) | `1` | `0` off, `1` on |
| `Ports > Port 1 > Wireless Links > …` | Associated clients (while the simulation runs) | empty | `Type` = `5` |
| `Ports > Port 0 > Link to <device> > …` | Ethernet cabling | none | as on any device |

**Radios by model** (Port 1 `Port Type`):

| Model | Port 0 | Radio | Bands |
|---|---|---|---|
| AccessPoint-PT | FastEthernet (`3`) | `9`, 802.11b/g | 2.4 GHz |
| AccessPoint-PT-A | FastEthernet (`3`) | `11`, 802.11a | 5 GHz |
| AccessPoint-PT-N | FastEthernet (`3`) | `10`, 802.11n | both items present (2.4 GHz `6`, 5 GHz `112`) |
| AccessPoint-PT-AC | GigabitEthernet (`4`) | `45`, 802.11ac | 5 GHz |

## Traps

- **Authentication only changes when the key is committed.** Clicking WPA-PSK or WPA2-PSK changed nothing until a passphrase was typed. Clicking WEP changed nothing until the WEP key field got a **Return**; Tab didn't commit it. Tell students to press Return after typing a key, then check the setting stuck.
- Switching from WPA-PSK to WPA2-PSK, once a passphrase exists, changes `Authen Type` right away.
- An old key stays in the live tree after changing modes (a PSK `PassPhrase` was still there with WEP selected). After save and reopen only the active mode's key was kept. Don't grade the inactive key.
- The AP has no IP address of its own (no IP items), so there's nothing to address-grade on it.
