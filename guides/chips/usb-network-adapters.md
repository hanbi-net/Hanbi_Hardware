# USB network adapters

How a laptop or a one-port PC gets its second port. Checked on 18 December 2026, against OPNsense 26.7 (FreeBSD 15.1).

## Support

- **Realtek RTL8152, RTL8153 and RTL8156: driver ure**, built into FreeBSD [1].
- **ASIX AX88179 and AX88178A: driver axge**, built into FreeBSD [2].
- Built in does not mean steady: a firewall is on all day, and USB adapters are the weak spot in the reports below and in our own runs. Use one to try OPNsense; keep an Intel port for the long run.

## Reported problems

- An AX88179 adapter dropping to 100 Mbps on FreeBSD 15.1 and OPNsense 26.7, December 2026 [R1].

## Tested by us

- A USB network adapter (exact model not recorded) carried a firewall's WAN and management ports. It works, but must stay plugged in: unplug it and the firewall's DHCP service (Kea) stops on every network. See [Parts](https://hanbi.net/hardware/parts/).
- 20 November to 15 December 2026, an old laptop with two Realtek USB adapters: three kernel panics in four weeks and 808 "spurious link down" messages from one adapter in one boot; the cause is not proven. In October the same kind of adapter dropped its link under real traffic on another laptop, through three different USB hubs.

## Sources

1. FreeBSD manual, ure(4): <https://man.freebsd.org/ure(4)>
2. FreeBSD manual, axge(4) (Debian's copy): <https://dyn.manpages.debian.org/trixie/freebsd-manpages/axge.4freebsd>

## Reports

R1. FreeBSD forums, an ASIX AX88179 USB adapter dropping to 100 Mbps on FreeBSD 15.1 and OPNsense 26.7, December 2026: <https://forums.freebsd.org/threads/j5-create-usb-3-0-ethernet-adapter-keep-dropping-to-100mbps-ethernet-with-freebsd-15-1-asix-88179.104602/>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
