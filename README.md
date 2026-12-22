# Packet Tracer 9.2 Grading Reference

A reference for instructors who build their own graded Cisco Packet Tracer activities (`.pka` files).
It explains what Packet Tracer 9.2 can grade, what each item's values mean, and the traps that can cost a correct student points.

## Start here

| Document | What it's for |
|---|---|
| **[Custom PKA Lab Guide](PT92_Custom_PKA_Lab_Guide.md)** | Read first. How grading works, what's safe to grade, 29 traps to check your lab against, author locks, and a checklist for testing a lab before you hand it out. |
| **[Gradable Items Reference](PT92_Gradable_Items_Reference.md)** | Look-up tables for the numeric codes Packet Tracer shows (port modes, EtherChannel, port security, VTY settings, wireless security, cable and port types), with notes beside items that behave oddly. |
| [PDF of both](PT92_Custom_PKA_Lab_Guide_and_Reference.pdf) | The guide and reference in one printable file. |
| [`devices/`](devices/) | One file per model: every gradable item, its default, the values seen and the command that produced each one. Covers 27 routers and switches plus PC, Laptop, Server, TabletPC, the wireless LAN controllers (WLC-3504, WLC-2504, WLC-PT), lightweight and autonomous access points, and the home wireless router. |
| [Router and switch matrix](router_switch_matrix.md) | Which routers and switches support each group of items. |
| [`data/`](data/) | `pt92_device_models.csv` (the 172 models PT 9.2 can create) and `pt92_gradable_items.csv` (every item across all models, with defaults). |

HTML versions of the guide, reference and device files sit next to the Markdown files.

## How the information was gathered

Everything was observed in **Packet Tracer 9.2** in December 2026:

- For each model, a new device was configured one command at a time, and its gradable items were read before and after each command.
  The device files list only values actually seen, with the command that produced them.
- Twelve Cisco NetAcad CCNA v8.0 activities were completed end to end, saved, reopened and graded, to confirm which items score correctly and to find traps.

Where something wasn't tested, the documents say so. Packet Tracer updates can change behavior, so re-check anything critical in your own version.

## Not covered yet

Code tests on an MCU and on Visual programs (SBC Python and PLC JavaScript were tested), ladder logic downloaded from the Ladder Logic Editor, and a static DNS server typed by hand on a smartphone.

## Disclaimer

This is an independent project, not affiliated with or endorsed by Cisco Systems, Inc. Cisco, Packet Tracer and NetAcad
are trademarks of Cisco Systems, Inc. This repository contains no Cisco activity files, lab documents or answer keys.

## License

The documentation and data in this repository are licensed under [CC BY 4.0](LICENSE).
