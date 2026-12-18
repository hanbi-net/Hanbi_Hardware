# Intel I225 and I226 (2.5 Gb ports)

The chips on most four-port fanless mini PCs. Checked on 18 December 2026, against OPNsense 26.7 (FreeBSD 15.1).

## Support

- **Driver: igc**, built into FreeBSD 15.1, which lists the I225 and I226 [1]. Nothing to install.
- OPNsense 26.7.2 turned off PCIe ASPM, a power-saving feature, on these ports "to improve stability" [2].
- The I225 came in several revisions; the later B3 (shown as `rev=0x03` by `pciconf -lv`) is the one owners recommend, since the earlier ones had known faults [R1].

## Reported working

- 2026: forum owners say the I226 works, and that the faster N3xx chips beside it run hotter than the N1xx [R2].

## Reported problems

- Input errors and a slow WAN on I226 ports of a ten-port board, cause not found (thread from 2023) [R3].
- A six-port I226 box freezing about once a day, cause not found by the end of the thread; replies pointed at the memory (May 2026) [R4].
- Short link drops ("flapping") on I226 ports, with a fix through power-management settings, written up for OPNsense 26.1.6 in June 2026 [R5].

## Tested by us

- Works as the firewall's ports (WAN, LAN, VLANs, spare ports), on the Protectli Vault V1410 and a four-port J3710 box. See [Parts](https://hanbi.net/hardware/parts/).

## Sources

1. FreeBSD 15.1 Hardware Notes: <https://www.freebsd.org/releases/15.1R/hardware>
2. OPNsense, "26.7 Series" release notes: <https://docs.opnsense.org/releases/CE_26.7.html>

## Reports

R1. Netgate forum, "Intel Ethernet Controller I225-LM Support?", December 2021: <https://forum.netgate.com/post/1013035>
R2. OPNsense forum, "State of i226 compatibility", 9 to 10 March 2026: <https://forum.opnsense.org/index.php?topic=51218.0>
R3. OPNsense forum, "Intel I226-V input errors / slow WAN speed", 2023: <https://forum.opnsense.org/index.php?topic=37717.0>
R4. OPNsense forum, "TOPTON Mini PC Running OPNSense Frequent Freezing", from 4 May 2026: <https://forum.opnsense.org/index.php?topic=51792.0>
R5. ComputingForGeeks, "Fix Intel i226-V Random NIC Drops on OPNsense", June 2026: <https://computingforgeeks.com/?p=169605>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
