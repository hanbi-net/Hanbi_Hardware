# Choosing a box for OPNsense

Any x86 box that runs OPNsense runs Pazuzu. These are the five things to check before you buy; each one links to the
boxes people have tested.

## 1. x86 with AES-NI

The encrypted DNS runs faster with it. Most Intel and AMD chips from the last ten years have it, but some older
Celerons, Atoms and Core i3s don't, so check the chip's page. [See the list](https://hanbi.net/hardware/).

## 2. Intel network ports, named per port

The maker's sheet should say which chip is on each port (i225-V, i226-V, i210); "Gigabit" alone is not enough.
[See the list](https://hanbi.net/hardware/), and the network chips tried so far on [Parts](https://hanbi.net/hardware/parts/).

## 3. Fanless

No fan means no fan to fail and nothing to hear; a fan is fine in a closet. [See the list](https://hanbi.net/hardware/).

## 4. Class B

FCC Class B means it meets the stricter limits for interference in homes; in Europe, look for EN 55032 Class B on the
declaration. [See the list](https://hanbi.net/hardware/).

## 5. No operating system

You install OPNsense yourself (see [Getting OPNsense](https://hanbi.net/hardware/getting-opnsense/)); a box sold with
Windows or a maker's own firewall costs more and gets wiped.

Not sure? Ask on [r/hanbi_net](https://www.reddit.com/r/hanbi_net/) with the maker's sheet; Hanbi's own boxes are
[on the list](https://hanbi.net/hardware/).

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
