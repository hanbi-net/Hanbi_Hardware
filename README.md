# Hanbi Hardware

Hardware that has been tried with Pazuzu on OPNsense, and what happened. The Hardware pages on hanbi.net are built
from the files here.

- `devices/`: one file per whole box (a firewall you can buy or build). Use `template/device.yaml`.
- `parts.yaml`: parts that go in or on a box (Wi-Fi cards, network adapters, Bluetooth dongles, hotspots), each with
  what it was tried for and the result.
- `manifest.yaml` and `assets/proof/`: proof screenshots, each with exactly what was tested.
- `COORDINATION.md`: the tiers, the certification test and the rules for links.

## What a result means

Every result says what was tested, on which OPNsense and Pazuzu versions, on what date and by whom. "Works" means it
did that one job in that test. It never means a part or a box is secure.

A part that failed stays listed, with the reason, so nobody buys it for that job.

## Sending a result

Without GitHub: fill in `template/result.txt` and post it on [r/hanbi_net](https://www.reddit.com/r/hanbi_net/)
with the Hardware result flair, or email it to feedback@hanbi.net. Hanbi writes the entry from it.

With GitHub:

1. Run the Pazuzu setup on your box.
2. For a whole box, copy `template/device.yaml` to `devices/<maker>-<model>.yaml` and fill it in (the commands below
   give you the details). For a part, add an entry to `parts.yaml` in the same shape as the others.
3. Leave out serial numbers, IP and hardware addresses, Wi-Fi names, keys and QR codes, in the text and in photos.
4. Open a pull request. Hanbi reviews it before it shows on the site.

## Finding your box's details

Open a shell on the box: at its console, sign in as root and choose 8 (Shell), or connect over SSH if you have it
on. Then run these. They only read, and they work in the OPNsense shell and in plain `sh`.

    kenv smbios.system.maker
    kenv smbios.system.product
    kenv smbios.system.version
    kenv smbios.bios.version
    sysctl -n hw.model hw.ncpu
    grep "real memory" /var/run/dmesg.boot
    geom disk list | grep -E "Name|descr|Mediasize"
    pciconf -lv | grep -B3 "= network"
    usbconfig
    opnsense-version

| Field | Where it comes from |
| --- | --- |
| `maker`, `model` | The two `kenv smbios.system` lines. Some makers put the model in `system.version` instead. |
| `cpu` | `hw.model`; `hw.ncpu` is the number of threads. |
| `ram` | The `real memory` line, in MB. |
| `storage` | Each disk's `descr` and `Mediasize`. |
| `ports` | Each network chip from `pciconf`. The name before the `@` is its driver (`igc0`, `alc0`); `none` means OPNsense has no driver for it. For a USB network adapter, `usbconfig` shows its speed: `HIGH` is USB 2.0 (480 Mbps), `SUPER` is USB 3. |
| `tested.opnsense` | `opnsense-version`. |
| `notes` | The BIOS version, from `kenv smbios.bios.version`. |

These print no serial numbers or addresses; the `grep` on the disk list keeps the disk's serial number out.

Paste only what the ten commands print. If you add other output, remove hardware (MAC) addresses and serial numbers
first.

## Licence

Apache-2.0 (see `LICENSE`), print files included. The licence covers the files, not the Hanbi or Pazuzu names or
logos. A box you build yourself is not a Hanbi box, and is not Hanbi Certified unless Hanbi certifies it.
