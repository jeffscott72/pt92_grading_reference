# Lightweight access points (LAP-PT, 3702i): gradable items (PT 9.2)

Full item lists with defaults: `LAP-PT_gradable_items.csv`, `3702i_gradable_items.csv`. Both models have the same tree.

A lightweight AP has **no settings of its own to grade.** Its SSIDs, security and VLANs come from the WLC it joins over CAPWAP; grade those on the WLC ([WLC_gradable_items.md](WLC_gradable_items.md)). The LAP has no CLI.

| Item | Meaning | Default | Values seen |
|---|---|---|---|
| `Power` | Device powered on | `1` | `0`, `1` |
| `Ports > GigabitEthernet0 > Link to <device> > …` | Cabling to the switch (`Type`, `Connects to <port>`) | none | as on any device |
| `Ports > GigabitEthernet0 > DHCP client enable` | Gets its address by DHCP | `1` | `1` in every sample |
| `Ports > GigabitEthernet0 > IP Address` / `Subnet Mask` | Address learned by DHCP | `0.0.0.0` | an address once the simulation runs, e.g. `10.0.0.10` / `255.0.0.0` |
| `Ports > GigabitEthernet0 > Port Up` | Wired link up | `0` | `1` once cabled |
| `Ports > Dot11Radio0 > Wireless Links > Wireless Link to <client> > Connects to Wireless0` | A client associated with this AP | none | `<client>-Wireless0` |
| `Ports > Dot11Radio0 > Wireless Links > Wireless Link to <client> > Type` | Link type | none | `5` (wireless) |
| `Ports > Dot11Radio0 > Port Up` | Radio up | `0` | `1` once the AP has joined a WLC |

## Grading notes

- The address, `Port Up` and `Wireless Links` items fill in only while the simulation runs. In a saved file they read `0.0.0.0`, `0` and blank. Packet Tracer grades the live network, so they work in Check Results, but they depend on DHCP, the AP joining the WLC and the client connecting.
- **A good way to prove a WLAN works:** grade the client's `Wireless Links > Wireless Link to <AP>` item, or its DHCP-assigned address, instead of anything on the LAP.
- The AP's name in the WLC's `AP Groups > … > Access Points` list is its display name.
