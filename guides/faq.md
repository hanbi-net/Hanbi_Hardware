# Questions people ask

Short answers, each linked to the page that explains it with its sources. Checked on 18 December 2026, against OPNsense 26.7.

## What do I need at the least?

A 64-bit x86 computer with 3 GB of memory or more; OPNsense's recommended figures are a multi-core CPU, 8 GB and an
SSD. See [What should I run OPNsense on?](https://hanbi.net/hardware/what-to-run-it-on/) and
[What won't run OPNsense](https://hanbi.net/hardware/chips/wont-run/).

## Will a Raspberry Pi do?

No. OPNsense is built for 64-bit x86 only. See [What won't run OPNsense](https://hanbi.net/hardware/chips/wont-run/).

## Which network ports should I look for?

Intel, named per port: I226, I225, I210, I211. Realtek 2.5 Gb ports need a vendor driver and have more reported
problems. See [Intel I225 and I226](https://hanbi.net/hardware/chips/intel-2-5g/) and
[Realtek ports](https://hanbi.net/hardware/chips/realtek/).

## Do I need AES-NI?

It makes the encrypted DNS faster; most Intel and AMD chips from the last ten years have it, some older ones don't.
See [Choosing a box](https://hanbi.net/hardware/choosing/).

## Can the firewall do my Wi-Fi too?

Use a separate access point. A Wi-Fi adapter in the firewall is useful as a backup internet connection through a
phone's hotspot. See [Wi-Fi chips](https://hanbi.net/hardware/chips/wifi/).

## Is a USB network adapter OK?

To try OPNsense, yes. To keep it running all day, an Intel port is the safer choice. See
[USB network adapters](https://hanbi.net/hardware/chips/usb-network-adapters/).

## How much memory for Zenarmor?

At least 1 GB, and at least 8 GB if its reports use Elasticsearch. See
[What should I run OPNsense on?](https://hanbi.net/hardware/what-to-run-it-on/#how-much-memory).

## Can I run it in Proxmox or another virtual machine?

Yes, with at least 3 GB of memory and hardware offloading off; when the host restarts, the internet goes with it.
See [What should I run OPNsense on?](https://hanbi.net/hardware/what-to-run-it-on/#in-a-virtual-machine-proxmox-and-others).

## Which Bluetooth dongle works with Pazuzu?

Two are tested: a CSR 8510 and a TP-Link UB500. See [Bluetooth dongles](https://hanbi.net/hardware/chips/bluetooth/).

## My box isn't listed. How do I add it?

Run the test and send the result: a Reddit post, an email or a pull request. See
[Contribute](https://hanbi.net/hardware/contribute/#send-a-result).

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
