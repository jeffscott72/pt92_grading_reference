# Building Custom Packet Tracer 9.2 Labs That Grade Correctly

A practical guide for instructors who write their own graded Packet Tracer activities (`.pka` files) with the Activity Wizard.

Everything here was tested in **Packet Tracer 9.2** (December 2026): by configuring devices, saving, reopening, and reading
the score, and by completing 12 Cisco NetAcad CCNA v8.0 activities end to end. Where something wasn't tested, it says so.
The companion file, **[PT92_Gradable_Items_Reference.md](PT92_Gradable_Items_Reference.md)**, lists what each item means
and the codes Packet Tracer uses for its values.

---

## 1. How Packet Tracer grades an activity

- **The answer network is the key.** In the Activity Wizard you build the finished network, then tick the **assessment items**
  you want graded in its tree. Each ticked item stores the answer network's value as the expected value.
- **Every device is a tree of items.** For example, `Ports > GigabitEthernet0/0/1 > IP Address` or
  `VTY Lines > 0 > Transport Input`. Many values are **numeric codes**, not words: a trunk port shows `Port Mode = 0`,
  and SSH-only VTY lines show `Transport Input = 2`. Check Results shows these numbers, so keep the reference handy.
- **Two percentages.** *Items* percentage = items correct ÷ items ticked. *Points* percentage weights each item by
  the points you give it. A troubleshooting lab can differ noticeably between the two (one CCNA1 starter showed 9.1% of items but 6.25% of points).
- **Connectivity tests** are the PDUs in the answer network's first scenario. In Activity Wizard > Answer Network > Connectivity Test,
  set each one to `Successful` or `Fail` (or `Do Not Test`) and give it points. They are sent through the student's network when the student
  clicks **Check Results**, and they count there (3 items + 3 tests showed `5/6`). The Completion line doesn't include them: it shows `100%*`
  until every item is right, whatever the tests say.
- **Devices are matched by the device, not its label.** Renaming a device the student added (display name or hostname) did
  not lower the score in testing. Grade `Host Name` explicitly if the name matters.
- **Items only exist when something creates them.** A port-security, EtherChannel, HSRP, ACL or cable item appears in the
  tree only once it's configured or connected. If the student never configures it, the item is simply wrong (missing).

## 2. Choosing what to grade

These were confirmed in complete labs that scored 100 when done correctly:

| Area | Examples of items that worked |
|---|---|
| Addressing | interface IPv4/IPv6 addresses and prefixes, link-local, SVIs, PC/server IP, mask, gateway, DNS, DHCP client on/off |
| Device security | hostname, `enable secret`, local users (`username … secret`), console and VTY passwords, `login local`, `transport input ssh`, exec-timeout, `service password-encryption`, `security passwords min-length`, `login block-for`, RSA modulus, SSH version, MOTD banner |
| Switching | trunk mode, native VLAN, DTP mode, port shutdown, EtherChannel group and mode (LACP/PAgP/on), port security (enabled, maximum, violation, sticky), STP VLAN priority |
| Routing and services | HSRP (virtual IP, priority, preempt), default gateway on switches, DHCPv4 pools and exclusions, Layer 3 EtherChannel with an IP address |
| Cabling and Physical Mode | which cable type joins which ports, device power, where a device sits (rack, table, not the shelf) |
| Wireless | WLC WLAN enabled and security mode, laptop WPA2-Enterprise user ID, home router WAN DHCP and LAN DHCP DNS, host DHCP client |

Router-on-a-stick subinterfaces and static routes were also checked in graded Cisco activities, and OSPF, ACLs and NAT in a test activity
graded with correct and incorrect answers. The reference lists what each one accepts ("How routing and security items compare").
Server services (DHCP, DNS, FTP, AAA, email, NTP, HTTP) were tested the same way; see "Server services" in the reference.
So was Call Manager Express on a router; see "IP phones and voice" in the reference.
IoT registration and device states were tested in a new Activity Wizard activity; see "IoT devices" in the reference. IoT programs can be graded through values the program sets and through Code Testing; see "IoT programming" in the reference.
So were ASA firewalls (5506-X and 5505); see "ASA firewalls" in the reference.

**Passwords and secrets grade by hash, and that works.** Packet Tracer uses a fixed salt (`$1$mERr$…`), so a student
who types the right password produces exactly the expected hash. Students choosing their own password won't match, so give them the password.

**Tips:**
- Untick items you don't care about. Every ticked item counts equally in the items percentage, and a lab that ticks
  20 shut-down switch ports for one instruction lets that instruction dominate the grade. Points can rebalance it.
- Prefer the item that proves the skill over the one that merely changed. For a fiber link, grade the cable `Type` or the port's
  `Port Type` (5 or 6), not speed and duplex: those items disappear from fiber ports.
- A **blank expected value** acted as "anything is acceptable" in the case tested: a MOTD banner with a blank expected value accepted any text.
  For `Physical Location`, blank meant "anywhere except the Inventory Shelf".

## 3. Traps: ways a correct student can still lose points

Check your lab against this list. Each item was seen in testing.

| Trap | What happens | What to do |
|---|---|---|
| **Items that need traffic** | Port-security **sticky MACs** are only learned when the PC sends traffic. A correctly configured file with no pings scored 94.4. | Tell students to ping, or untick the sticky MAC items and grade `Sticky Enabled` instead. |
| **PC `ipv6config` overwrites the IPv4 gateway** | `ipv6config <addr>/<len> <gateway>` writes the IPv6 gateway into the **IPv4** `Default Gateway` item as well. | Have students set IPv6 first and IPv4 (`ipconfig`) last, or set both in the IP Configuration window. |
| **PC link-local addresses** | A PC's link-local address can't be set from the Command Prompt. | Students must use Desktop > IP Configuration. Say so in the instructions. |
| **Wireless profiles override the Config tab** | On a laptop, a change made only on the Config tab's wireless settings reverted after save and reopen, because the laptop's saved **PC Wireless profile** was applied again. The same change made in the profile stuck. | Tell students to fix wireless settings in Desktop > PC Wireless > Profiles. When editing a profile they must retype the password, which isn't shown. |
| **Devices on the Inventory Shelf** | In Physical Mode, a device still on the shelf can't be powered on or cabled. | Make "move it to the rack/table" an explicit step. |
| **Straight-through vs. crossover** | Both bring Gigabit links up (auto-MDIX), so connectivity can't tell them apart. Only the cable `Type` item can. | Grade `Type` if the cable choice matters; otherwise untick it. |
| **Port Up on the router end** | A router port shows up whenever it's `no shutdown`, even with the wrong cable. | Grade the far end, the cable `Type`, or a connectivity test. |
| **Startup Config** | This item is the **number of lines** in the saved startup-config, not yes/no. Only `copy running-config startup-config` set it; `write memory` did not. It isn't graded as an exact count: 91 lines passed against an expected 93. | Tell students to use `copy running-config startup-config`. |
| **Numbers students choose themselves** | The OSPF process ID and subinterface numbers are part of the item path. Process `1` instead of `10` failed every OSPF item; subinterface `.100` instead of `.10` failed its IP, mask and VLAN even with `encapsulation dot1Q 10`. | Give the process ID and subinterface numbers in the instructions. |
| **ACLs are compared as whole text** | Statements in another order, an added `remark` or `deny any`, or a named ACL in another letter case failed. `eq 80` vs `eq www`, and host bits in the address, didn't matter. | Give the exact statements and order, and say whether remarks are allowed. |
| **Settings with no item** | `overload` isn't stored in the NAT section, so NAT without it still passed. Setting only the OSPF hello interval leaves the dead interval at `40`. | Grade the running-config line `ip nat inside source list … overload` to require PAT. |
| **Names typed in server services** | A DHCP pool name, FTP user, AAA client name or email domain in a different letter case failed, and a misnamed pool fails every item in it. DNS record names were the exception (case didn't matter), but a CNAME target did. | Give exact names in the instructions, including case. |
| **Voice tags and ranges are in the item path** | `ephone-dn 1`, `ephone 1`, `dial-peer voice 10` and `auto assign 1 to 5` each name their items, so a student who picks other tag numbers or another range fails those items. Ephones created by phones registering are numbered in boot order. | Give the tags and range in the instructions, and check DNs rather than an auto-registered phone's MAC. No item records a call: use a screenshot. |
| **IoT values the wizard stores can be empty** | When the answer network was taken into the Activity Wizard, a Home Gateway thing's address, username and password were stored empty and the connection statuses `0`, so an exact answer failed them. | Check the expected values of the IoT items before you publish, and untick any you can't correct. |
| **IoT door open/closed can't be graded** | The Door is drawn closed each time the file opens, and its `door state` item didn't change when a student closed it. Fan and Webcam states graded correctly. | Don't grade the Door's state; use a screenshot. |
| **A keyword filter can drop items** | Saving in the Activity Wizard while the Assessment Tree was filtered took ticked items out of the score: a 10-item activity became 8. | Empty the Keyword box, click Filter, then save. Reopen the file and check the item count. |
| **Code tests need Dynamic Checking** | A code test with only the default Check Results trigger never runs in the grader, so it scored wrong on an exact answer (50% on a 2-item activity), while Check Results showed it correct. | Tick **Dynamic Checking** on every code test. |
| **Program values can already be right** | A value set by `setDeviceProperty` is saved in the file. With the initial network copied from the answer, an untouched starter scored 100%. | Clear or change the value in the initial network. Pair it with a code test, which checks that the program still runs. |
| **Programs restart with the last-run code** | Code fixed in the editor but not run before saving still ran the old version when the file was opened. | Tell students to click Run after their last change, then save. |
| **ASA next hops aren't graded** | The ASA's static route item holds the network, mask and interface but not the next hop, so a wrong next hop still passed. | Grade the saved `route` line (after `write memory`) or add a connectivity test. |
| **Saved-config lines can already be right** | Some ASA settings (`enable password`, `inspect icmp`) exist only as saved startup-config lines. With the initial network copied from the answer network, those lines were already there, so a student who never saved still passed. | Start from an unconfigured initial network when you grade saved lines, and tell students to `write memory`. |
| **Completion ignores connectivity tests** | With every item right and a test failing, Completion showed `100%*` while Check Results showed `5/6` and "incomplete". | Tell students to use Check Results, not the Completion line, to see if they're done. |
| **A `Fail` test passes on any broken network** | A test expecting PC1→SRV2 to be blocked by an ACL also passed when PC1 had no route at all. | Pair every `Fail` test with a `Successful` test from the same source. |
| **Tests run too soon can fail** | Right after opening, a test that needed ARP failed and passed on a second run. | Tell students to fast-forward time once before Check Results. |
| **Names in Check Results differ a little** | Check Results labels can differ from the Activity Wizard tree (for example `DNS Server IP` vs `DNS Server`, `Pool linksysPool` vs `linksysPool`). | Nothing to fix. Just don't be surprised. |
| **Score lags after a change** | Right after a change, the score can briefly still reflect the old value. | Students should fast-forward time once before checking. |
| **IOS-XE syntax varies by model** | The C9200L accepts only `ip domain name` and `no ip domain lookup` (no hyphen). | Use commands every model in your lab accepts. |
| **IOS-XE day-0 dialog** | IR1101, IR8340 and IE-9320 boot into a setup dialog that requires a strong enable secret. | Pre-configure them in the initial network, or warn students. |
| **PC DHCP from the command line** | `ipconfig /dhcp` isn't a PT command. `ipconfig /renew` works once DHCP is selected. | Point students to IP Configuration > DHCP. |

## 4. Author locks and their side effects

The Activity Wizard can lock interface features. Two had effects worth knowing:

- **Locking Fast Forward Time.** Pressing Fast Forward shows a "locked by author's design" message box. Students can live with that,
  but **any automated grader that fast-forwards will stall on that dialog** until someone clicks OK.
  If your department grades with a script, avoid this lock or tell whoever runs the grader.
- **Locking Configure** (clicking the device shows "Configure is locked" instead of opening it). Students must configure through another device, for example the router's
  web page from an admin PC. Make sure that PC is actually cabled and addressed. In one Cisco lab it isn't cabled in the starter,
  so students have to connect it first.
- A **WLC-3504** is configured only through its web page, and only over **https** (`https://<management IP>`). `http://` doesn't load.
  Put the full https address in the instructions.

## 5. Starter files and student identity

- Activities open with a **User Profile** box whose name defaults to **Guest**. Require students to replace Guest with their
  name: an unchanged Guest profile is the simplest sign that a file was submitted untouched, and graders use it to catch that.
- A fresh starter should score **0%**. If yours doesn't, some ticked items are already correct in the initial network.
  That's normal for troubleshooting labs, where the starter is partly right, but decide whether you want students to get that credit.
- Password-protect the activity (Activity Wizard > password) and keep a record of it: anyone grading the files later needs it.

## 6. Test your lab before you release it

1. **Complete it yourself** exactly as a student would: CLI and GUI, not shortcuts. Include every ping the lab asks for.
2. **Save, close, reopen.** Some settings that looked correct before saving did not survive reopening (see the wireless profile trap).
3. Open **Check Results** after fast-forwarding once. You should see **100%**.
4. **Make one realistic mistake** (wrong VLAN, wrong cable, a skipped `copy run start`) and confirm the score drops on the item you expect.
5. **Open the untouched starter** and confirm it scores 0% (or the starting credit you intend).
6. If you grade with a script, run it on your completed file and the starter before handing the lab out.

## 7. Using the reference

[PT92_Gradable_Items_Reference.md](PT92_Gradable_Items_Reference.md) has:
- what the common codes mean (switch port modes, channel modes, port security, VTY settings, wireless security, cable types, port types);
- notes on hosts, servers, wireless and Physical Mode;
- links to a per-device file for each of 27 routers and switches plus PC, Laptop, Server, TabletPC, the wireless LAN controllers, lightweight and autonomous access points, and the home wireless router,
  listing every gradable item, its default, and the commands that change it.
