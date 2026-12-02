<p align="center"><img src="assets/hanbi-mark.png" alt="Hanbi" width="96"></p>
<h1 align="center">Hanbi Hardware</h1>
<p align="center">Boxes and parts that have been tried with Pazuzu on OPNsense, and what happened.</p>
<p align="center">
  <a href="https://hanbi.net/hardware/certified/"><img alt="Hanbi Certified: 0 boxes" src="https://img.shields.io/badge/Hanbi%20Certified-0%20boxes-39541A"></a>
  <a href="LICENSE"><img alt="Licence: Apache-2.0" src="https://img.shields.io/badge/licence-Apache--2.0-blue"></a>
  <a href="https://hanbi.net/hardware/"><img alt="hanbi.net/hardware" src="https://img.shields.io/badge/hanbi.net-hardware-39541A"></a>
</p>

## 🧭 Start here

Pick one row. The time is for that first step.

| You have | Do this first | Time |
|---|---|---|
| A box running Pazuzu, five minutes | [Send a result](#-sending-a-result): the ten commands, pasted into a post or an email | 5 min |
| A box, and GitHub | The same, as a pull request with a `devices/` file | 15 min |
| A part you tried (Wi-Fi card, USB adapter, dongle) | One line in `parts.yaml`, or the same post with "part" in the title | 5 min |
| No box yet | [Choosing a box for OPNsense](https://hanbi.net/hardware/choosing/) and the Certified table below | 10 min |

## 🏅 Hanbi Certified

| Model | CPU | Ports | Tested on | Entry |
| --- | --- | --- | --- | --- |
| None yet | | | | |

**[Run the test on your box](#-sending-a-result)**: send the result as a Reddit post, an email or a pull request.

The Hardware pages on hanbi.net are built from the files here.

- `devices/`: one file per whole box (a firewall you can buy or build). Use `template/device.yaml`.
- `parts.yaml`: parts that go in or on a box (Wi-Fi cards, network adapters, Bluetooth dongles, hotspots), each with
  what it was tried for and the result.
- `manifest.yaml` and `assets/proof/`: proof screenshots, each with exactly what was tested.
- `COORDINATION.md`: the tiers, the certification test and the rules for links.

## 🔍 What a result means

**"Works" means it did that one job in that test.** Every result says what was tested, on which OPNsense and Pazuzu
versions, on what date and by whom. It never means a part or a box is secure.

**A part that failed stays listed, with the reason**, so nobody buys it for that job.

| The entry says | It means | Do next |
|---|---|---|
| **Hanbi Certified** | Hanbi ran the full test on this box: every setup stage, services up after a restart, the ten commands on record. | Buy with the ports and version the entry names. |
| **Community tested** | One person's result for one job, as sent. Hanbi checked the file, not the box. | Read the test date and version; send your own if it differs. |
| **Known not to work** | Failed at a named stage on a named version. | Avoid it for that job, or send a result on a newer version. |

## 📬 Sending a result

**Without GitHub, five minutes:** fill in `template/result.txt` and post it on [r/hanbi_net](https://www.reddit.com/r/hanbi_net/)
with the Hardware result flair, or email it to feedback@hanbi.net. Hanbi writes the entry from it.

With GitHub:

1. Run the Pazuzu setup on your box.
2. For a whole box, copy `template/device.yaml` to `devices/<maker>-<model>.yaml` and fill it in (the commands below
   give you the details). For a part, add an entry to `parts.yaml` in the same shape as the others.
3. Leave out serial numbers, IP and hardware addresses, Wi-Fi names, keys and QR codes, in the text and in photos.
4. Open a pull request. Hanbi reviews it before it shows on the site.

## 🧾 Finding your box's details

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

## ⚖️ Licence

Apache-2.0 (see `LICENSE`), print files included. The licence covers the files, not the Hanbi or Pazuzu names or
logos. A box you build yourself is not a Hanbi box, and is not Hanbi Certified unless Hanbi certifies it.
