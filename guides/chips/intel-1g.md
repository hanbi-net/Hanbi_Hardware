# Intel 1 Gb ports (I210, I211, I219, I350 and kin)

The chips on many office PCs, older firewall boxes and add-in cards. Checked on 18 December 2026, against OPNsense 26.7 (FreeBSD 15.1).

## Support

- **Driver: em**, built into FreeBSD. It covers the chips on the board's own chipset (the i217, i218 and i219 among them) and shows the PCI Express ones (82575, 82576, 82580, i210, i211 and i35x) as **igb** ports [1].
- Nothing to install. OPNsense's own advice is Intel network cards: they "are reliable, fast and not error-prone" [2].

## Tested by us

- None yet. Send a result if you have one: <https://hanbi.net/hardware/contribute/>

## Sources

1. FreeBSD manual, em(4): <https://man.freebsd.org/em/4>
2. OPNsense documentation, "Hardware sizing & setup": <https://docs.opnsense.org/manual/hardware.html>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
