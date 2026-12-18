# Wi-Fi chips

What a Wi-Fi card or USB adapter can do in a firewall. Checked on 18 December 2026, against OPNsense 26.7 (FreeBSD 15.1).

## The short answer

Use a separate access point for your Wi-Fi. OPNsense's own page says results "may vary" and that "most companies use separate access points", because "most devices expect wireless-ac, which isn't supported" [1]. A Wi-Fi adapter in the firewall is still useful as a client: a backup internet connection through a phone's hotspot.

## By driver

- **ath (Atheros PCIe cards):** FreeBSD's manual lists host-based access point operation [2]; one owner reports Atheros AR9280 and AR9380 cards working as access points [R1].
- **run (Ralink USB, such as the RT3071 and RT5370):** no clear source either way; our RT3071 is to be tested again (below).
- **rtwn (Realtek USB, such as the RTL8188EU):** access point mode was added in 2015 [3], but a FreeBSD bug report from February 2024 shows it failing to send beacons in that mode [R2].
- **iwm, iwlwifi (Intel):** FreeBSD 15.1 lists them [4], but FreeBSD's own status report at the end of 2025 still described the newer drivers as limited [5], and an Intel Wi-Fi 7 card on OPNsense 26.7.11 refused access point mode ("HOSTAP mode not supported"), December 2026 [R3].

## Tested by us

- An Intel Centrino card (iwn): joins a phone's hotspot, works; cannot host a network.
- A Realtek USB adapter (rtwn): could not host a network.
- A Ralink RT3071 USB adapter (run): hosting a network to be tested again.
- Each result, with its version, is on [Parts](https://hanbi.net/hardware/parts/) or [Known not to work](https://hanbi.net/hardware/not-working/).

## Sources

1. OPNsense documentation, "Wireless": <https://docs.opnsense.org/manual/wireless.html>
2. FreeBSD manual, ath(4): <https://man.freebsd.org/ath>
3. FreeBSD source review, "urtwn(4): add HOSTAP mode support" (rS290631): <https://reviews.freebsd.org/rS290631>
4. FreeBSD 15.1 Hardware Notes: <https://www.freebsd.org/releases/15.1R/hardware>
5. FreeBSD status report, October to December 2025, "LinuxKPI 802.11 and Native Wireless Update": <https://www.freebsd.org/status/report-2025-10-2025-12/lkpi-wireless/>

## Reports

R1. FreeBSD forums, "Wireless Access Point in FreeBSD": <https://forums.freebsd.org/threads/wireless-access-point-in-freebsd.54269/latest>
R2. FreeBSD bug 276375, "hostapd: not setting up properly interfaces", February 2024: <https://bugs.freebsd.org/bugzilla/show_bug.cgi?id=276375>
R3. OPNsense forum, "Intel BE200 - iwlwifi0: HOSTAP mode not supported", 13 December 2026: <https://forum.opnsense.org/index.php?topic=53560.0>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
