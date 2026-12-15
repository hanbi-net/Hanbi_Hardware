# What should I run OPNsense on?

The question comes up every week. This page answers it from the people who make the software first: OPNsense's own
documentation, FreeBSD's hardware notes (OPNsense 26.7 is built on FreeBSD 15.1 [2]) and Zenarmor's requirements,
linked under [Sources](#sources). Forum posts are listed apart, under [Reports](#reports), each with its
date: one person's result is a report, never proof. What we ran ourselves is kept apart again, under
[Tested by us](#tested-by-us). Checked on 15 December 2026, against OPNsense 26.7.11.

## The short answer

- **A 64-bit x86 computer.** OPNsense is built for x86-64 (amd64) only [1].
- **Two or more cores, 8 GB of memory and an SSD.** OPNsense's "recommended" figures are a 1.5 GHz multi-core CPU,
  8 GB of memory and a 120 GB SSD; its minimum is 3 GB of memory, which the installer needs [1].
- **Intel network ports.** In OPNsense's own words, Intel network cards "are reliable, fast and not error-prone" [1].
  Ask which chip is on each port; [Choosing a box](https://hanbi.net/hardware/choosing/) says what to look for.

## A budget mini PC (N100, N5105 and the like, with Intel i226)

The most common answer, and a sound one if the ports are Intel. FreeBSD's igc driver covers the I225 and I226
2.5 Gb chips these boxes use [3], and OPNsense 26.7.2 turned off a power-saving feature (PCIe ASPM) on them "to
improve stability" [2]. Forum reports in 2026 say the I226 works [R1]; one owner of a six-port box with I226 ports
had it freeze about once a day, with no cause found by the end of the thread (replies pointed at the memory) [R2].
The faster N3xx chips run hotter than the N1xx [R1], which matters in a fanless case.

## An old PC or laptop

It works if it is 64-bit and has 3 GB of memory or more [1]. The catch is the network ports:

- **A laptop has one port.** The second is usually a USB adapter. FreeBSD has drivers for the common ones (Realtek
  RTL8152, RTL8153 and RTL8156 through ure; ASIX AX88179 through axge) [3], but USB adapters are the weak spot, in a
  report we found [R3] and in our own run [below](#tested-by-us). A firewall is on all day; use a USB adapter
  to try OPNsense, not to keep it.
- **Built-in Realtek ports** (re) work for many people, and FreeBSD's own manual names a vendor driver,
  realtek-re-kmod, to try if they misbehave [4]. The 2.5 Gb RTL8125 is not on the built-in driver's list [3]; it needs
  that vendor driver, and one of its updates in July 2026 broke recovery after a cable is unplugged and plugged back
  in [R4].
- **An Intel card in a free PCIe slot** fixes both, if the PC has one.

## In a virtual machine (Proxmox and others)

OPNsense installs on hypervisors that support FreeBSD; give it at least 3 GB of memory and an 8 GB disk, and turn off
hardware offloading in Interfaces, Settings [5]. A long-running forum guide for Proxmox [R5] adds: 8 GB or more, no
memory ballooning, the "host" CPU type, and virtio network adapters (often faster than passing the card through).
Zenarmor advises against a virtual firewall above 500 active devices and 500 Mbps of sustained traffic [10]. One thing
no setting changes: when the host restarts, the internet goes with it.

## Wi-Fi on the firewall

Use a separate access point. OPNsense's own page says results "may vary" and that "most companies use separate
access points", because "most devices expect wireless-ac, which isn't supported" [7]. FreeBSD 15.1 does list newer
Intel and Realtek Wi-Fi drivers [3], but FreeBSD's own status report at the end of 2025 still described them as
limited (one Realtek driver "stuck on basic rates" when sending) [8], and an Intel Wi-Fi 7 card on OPNsense 26.7.11
refused to act as an access point ("HOSTAP mode not supported") in December 2026 [R6]. A USB Wi-Fi adapter can still
earn its place as a backup internet connection through a phone's hotspot (see [Tested by us](#tested-by-us)).

## How much memory

- **The firewall alone:** 3 GB to install, 8 GB recommended [1].
- **Zenarmor:** 1 GB at the least; at least 8 GB if its reports use Elasticsearch [6]. Its table starts at 1 GB for
  up to 50 active devices and 300 Mbps, and asks 8 GB at 100 to 250 devices and 1 Gbps [6]. It gives no figure for
  its lighter SQLite reports.
- **Intrusion prevention (Suricata):** OPNsense gives no memory figure. Blocking mode (IPS) needs real network ports
  that support netmap, with hardware offloading off [9].
- **All of it at once:** our 8 GB box with Zenarmor (SQLite reports) and DNS and country blocklists sits at 87% of
  its memory in use [below](#tested-by-us): enough, with little to spare.

## Storage

An SSD: 40 GB is comfortable, 120 GB recommended [1]. Zenarmor's reports take about 5 MB per hour for each Mbps of
traffic [10]. Small built-in eMMC storage wears out under constant writes: Protectli recommends an NVMe SSD for
the system on its Vaults, "due to eMMC wearing down after intensive read/write cycles" [12].

## OPNsense's own boxes

Deciso, the company behind OPNsense, sells appliances made for it. The DEC740 and DEC750 are fanless, with an AMD
Ryzen Embedded CPU, 4 or 8 GB of memory, three 2.5 Gb ports and two 10 Gb SFP+ ports; Deciso gives about 1 Gbps
with threat protection on [11]. Buying one also pays the people who make OPNsense.

## Tested by us

Our own results, with dates. Each is one unit; a single unit is a report, not a pattern.

- **15 Dec 2026, Protectli Vault V1410** (Celeron N5105, four Intel I226 ports, 8 GB; bought by Hanbi): took over a working firewall's
  whole configuration in one morning and has run it since. First speed test 358 Mbps down, 768 up (one run, fibre).
  With Zenarmor (SQLite reports) and DNS and country blocklists, 87% of memory in use. Zenarmor's own hardware check
  suggested Elasticsearch only at 8 GB and four cores; we chose SQLite to keep it light.
- **20 Nov to 15 Dec 2026, an old laptop with two Realtek USB network adapters (ure):** three kernel panics in four
  weeks, each in a different place, and 808 "spurious link down" messages from a USB adapter in one boot. The cause
  is not proven (the memory or the adapter's driver); a memory test is still to come. In October the same kind of
  adapter dropped its link under real traffic on another laptop, through three different USB hubs.
- **26 Oct 2026, MOGINSOK fanless N100** (four Intel I226 ports, 8 GB): one unit died after a restart.
- **Oct 2026, a four-port J3710 box** (four cores): ran our lab. An update from 26.7 to 26.7.7 restarted it by itself
  about 6 minutes in.
- **Wi-Fi and Bluetooth adapters:** an RT5370 USB adapter (run) works as a Wi-Fi client, our backup connection; an
  RTL8188EUS (rtwn) worked as a client in a virtual machine; an Intel iwn card could not host a network. A CSR8510
  Bluetooth dongle works; an RTL8761BU needs its firmware file. [Parts](https://hanbi.net/hardware/parts/) lists the parts results we have filed.

## Sources

1. OPNsense documentation, "Hardware sizing & setup": <https://docs.opnsense.org/manual/hardware.html>
2. OPNsense, "26.7 Series" release notes (26.7 on 15 July 2026; 26.7.2 on 12 August 2026): <https://docs.opnsense.org/releases/CE_26.7.html>
3. FreeBSD 15.1 Hardware Notes: <https://www.freebsd.org/releases/15.1R/hardware>
4. FreeBSD manual, re(4): <https://man.freebsd.org/re/4>
5. OPNsense documentation, "Virtual & Cloud-Based Installation": <https://docs.opnsense.org/manual/virtuals.html>
6. Zenarmor, "Hardware Requirements": <https://www.zenarmor.com/docs/introduction/hardware-requirements>
7. OPNsense documentation, "Wireless": <https://docs.opnsense.org/manual/wireless.html>
8. FreeBSD status report, October to December 2025, "LinuxKPI 802.11 and Native Wireless Update": <https://www.freebsd.org/status/report-2025-10-2025-12/lkpi-wireless/>
9. OPNsense documentation, "Intrusion Prevention System": <https://docs.opnsense.org/manual/ips.html>
10. OPNsense documentation, "Zenarmor (Sensei): Hardware Requirements": <https://docs.opnsense.org/vendor/sunnyvalley/zenarmor_hardwarerequirements.html>
11. OPNsense shop, DEC700 series: <https://shop.opnsense.com/dec700-series-opnsense-desktop-security-appliance/>
12. Protectli knowledge base, "V1000 Hardware Overview": <https://kb.protectli.com/kb/v1000-hardware-overview>

## Reports

R1. OPNsense forum, "State of i226 compatibility", 9 to 10 March 2026: <https://forum.opnsense.org/index.php?topic=51218.0>
R2. OPNsense forum, "TOPTON Mini PC Running OPNSense Frequent Freezing", from 4 May 2026: <https://forum.opnsense.org/index.php?topic=51792.0>
R3. FreeBSD forums, an ASIX AX88179 USB adapter dropping to 100 Mbps on FreeBSD 15.1 and OPNsense 26.7, December 2026: <https://forums.freebsd.org/threads/j5-create-usb-3-0-ethernet-adapter-keep-dropping-to-100mbps-ethernet-with-freebsd-15-1-asix-88179.104602/>
R4. OPNsense forum, "realtek-re-kmod 1102.01 regression: RTL8125 does not recover after physical link", 14 July 2026: <https://forum.opnsense.org/index.php?topic=52370.0>
R5. OPNsense forum, "[HOWTO] OpnSense under virtualisation (Proxmox et.al.)", from 21 November 2024: <https://forum.opnsense.org/index.php?topic=44159.0>
R6. OPNsense forum, "Intel BE200 - iwlwifi0: HOSTAP mode not supported", 13 December 2026: <https://forum.opnsense.org/index.php?topic=53560.0>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
