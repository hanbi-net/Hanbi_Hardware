# Bluetooth dongles

Pazuzu can use a USB Bluetooth dongle so a phone can set the box up. Checked on 18 December 2026.

## How Pazuzu uses it

Pazuzu talks to the dongle itself, over USB, rather than through the firewall's own Bluetooth support. So what matters is the chip inside the dongle, not the brand on it. On the box, `usbconfig` shows each dongle's ID; its first half is the maker's ID (0bda is Realtek, 0a12 is CSR, 8087 is Intel).

## Tested by us

- **CSR 8510:** pairs a phone to the box for setup. Works.
- **TP-Link UB500 (Realtek RTL8761B):** pairs a phone to the box for setup. Works; it needs its firmware file.
- **To test:** an Intel Wireless-AC 3165 card's built-in Bluetooth, the first Intel one.
- Each result is on [Parts](https://hanbi.net/hardware/parts/).

## Before you buy one

Many dongles sold as "Bluetooth 5.4" do not say which chip is inside. Until a chip has a result here, a dongle with a chip already listed above is the safer buy.

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
