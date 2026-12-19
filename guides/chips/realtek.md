# Realtek ports (RTL8111, RTL8125)

Common on cheaper mini PCs and desktop boards. Checked on 18 December 2026, against OPNsense 26.7 (FreeBSD 15.1).

## Support

- **1 Gb (RTL8111, RTL8168 and kin): driver re**, built into FreeBSD [1]. FreeBSD's own manual names a vendor driver, realtek-re-kmod, to try if they misbehave [2].
- **2.5 Gb (RTL8125): not in the built-in driver's list** [1]. On OPNsense it needs the vendor driver, installed as the os-realtek-re plugin; without it the ports are not seen [R1][R2].
- A newer FreeBSD driver for the RTL8125 family is being added to FreeBSD's development branch; it is not in the FreeBSD 15.1 that OPNsense 26.7 runs on [R3].

## Reported problems

- A GMKtec M5 with two RTL8125 ports, October 2025: one port not seen without the plugin, and with the plugin the other one broke [R1].
- RTL8125 with realtek-re-kmod 1102.01, July 2026: the port did not come back after its cable was unplugged and plugged back in; going back to 1101.00 fixed it [R2].
- Stability problems with Realtek ports coming and going across 2025 releases, reported by one owner, September 2025 [R4].

## Tested by us

- None yet. If your box has Realtek ports, a result is especially useful: <https://hanbi.net/hardware/contribute/>

## Sources

1. FreeBSD 15.1 Hardware Notes: <https://www.freebsd.org/releases/15.1R/hardware>
2. FreeBSD manual, re(4): <https://man.freebsd.org/re/4>

## Reports

R1. OPNsense forum, "RTL8125 not working even with os-realtek-re - any hope/help?", 6 October 2025: <https://forum.opnsense.org/index.php?topic=49179.0>
R2. OPNsense forum, "realtek-re-kmod 1102.01 regression: RTL8125 does not recover after physical link", 14 July 2026: <https://forum.opnsense.org/index.php?topic=52370.0>
R3. FreeBSD forums, "Realtek RTL8125/8126/8127 new driver 2.5/5/10GBE": <https://forums.freebsd.org/goto/post?id=745337>
R4. OPNsense forum, "OS-realtek-re not visible in GUI after uninstall then marked as misconfigured", 13 September 2025: <https://forum.opnsense.org/index.php?topic=48889.0>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
