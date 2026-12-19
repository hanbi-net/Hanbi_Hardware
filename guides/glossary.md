# Glossary

The words these pages use, in a line or two each.

## Access point mode

A Wi-Fi card hosting a network that phones and laptops join, instead of joining someone else's. Also called hostap.

## AES-NI

Instructions in the CPU that speed up AES encryption, used by encrypted connections such as encrypted DNS.

## ASPM

PCIe Active State Power Management: a power-saving feature for chips like network ports. OPNsense 26.7.2 turned it off
on Intel I225 and I226 ports.

## Driver

The part of the operating system that runs one kind of chip. On these pages the driver's short name (igc, re, ure)
tells you which chip family a port belongs to.

## eMMC

Small storage soldered to the board, common in cheap mini PCs. It wears under constant writes; an SSD lasts longer.

## Hardware offloading

Work a network chip does itself instead of the CPU. In a virtual machine, and for intrusion prevention, it is turned
off.

## igc, igb, em

FreeBSD's drivers for Intel network ports: igc for the 2.5 Gb I225 and I226; em and igb for Intel's 1 Gb chips.

## LAN

The network on your side of the firewall: your own devices.

## netmap

A fast way for software to see network traffic; OPNsense's intrusion prevention needs network ports that support it.

## re, ure, axge

FreeBSD's drivers for Realtek ports (re), Realtek USB adapters (ure) and ASIX USB adapters (axge).

## VLAN

One cable or port carrying several separate networks, each with its own number.

## WAN

The firewall's internet side: the port that goes to your modem or fibre box.

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
