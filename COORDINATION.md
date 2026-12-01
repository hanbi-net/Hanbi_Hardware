# Coordination

This repo is the source for the Hardware section of hanbi.net. Device entries are written here, and the site builds its pages from them.

## Layout

| Path | What it holds |
| --- | --- |
| `manifest.yaml` | Proof assets for posts and the site, each with what was tested |
| `assets/proof/` | Screenshots that `manifest.yaml` points to |
| `template/device.yaml` | The fields every device entry uses |
| `devices/` | One YAML file per whole box |
| `parts.yaml` | Parts tried with Pazuzu (Wi-Fi cards, network adapters, Bluetooth dongles, hotspots), one entry per part and job, each with its result |
| `guides/` | Step-by-step pages the site builds as they are; each cites its sources |

## Rules for anything published from here (18 Nov 2026)

- **Build from `main`.** The site builds the Hardware pages and Getting OPNsense from `main`; the working branch was
  merged into it on 18 Nov.
- **Screenshots carry the Hanbi stamp** before they go into `assets/proof/` or onto the site: a faint "© 2026 Hanbi
  LLC · hanbi.net" across the middle and a credit band under the picture. The box chat stamps them. Photos of a
  device's own hardware are ours to stamp too. A screenshot of someone else's website is not stamped as ours; the
  two ad-block proof photos carry "Test by Hanbi LLC · <the day of the test> · hanbi.net" in its place (legal's
  wording, 18 Nov; the box chat's `packaging/watermark.py --test-date "11 Nov 2026"`), so an old result never passes
  for a current one. Both are stamped so in `assets/proof/` (tested 11 Nov). The tested site's name and logo are
  never shown bigger than the screenshot already shows them.
- **The access point is "Hanbi Anzu"** (or "Anzu by Hanbi"), never "Anzu" alone.
- **Copyright lines name Hanbi LLC.**

## Pages the site builds

Hardware home, then seven pages under it:

1. **Hanbi Certified**: boxes that passed the public test; they carry the badge.
2. **Community tested**: clean runs reported by contributors, reviewed by Hanbi.
3. **Known not to work**: tried and failed, with the reason and the version: boxes, and parts at the job they failed.
4. **Untested candidates**: boxes picked from research that nobody has run the public test on yet.
5. **Parts**: parts that did a job, or wait on a retest, from `parts.yaml`.
6. **Build your own Hanbi**: parts list, print files and the step-by-step build.
7. **Contribute**: the result template, and the device template for a pull request.

Each device in the first four lists gets its own page, built from its file in `devices/`.

## Parts

`parts.yaml` lists each part once per job it was tried for, with `result` works, fails or retest.

- A part that fails goes on Known not to work, named with the job it failed at, for example "Intel Centrino Wi-Fi
  card (iwn driver): host a network". The same part can work at another job, so a failure never stands for the
  whole part.
- Parts that work, and parts waiting on a retest, go on the Parts page, grouped by kind, each with its job.
- A part carries no tier and no badge. "Works" means it did that one job in that test.

## Guides

| File | Page | State |
| --- | --- | --- |
| `guides/getting-opnsense.md` | Getting OPNsense: download it, check it, then try the live system or install it | Ready for the site. Checked 17 Nov 2026 against OPNsense 26.7; every step cites OPNsense's own pages |
| `guides/choosing-a-box.md` | Choosing a box for OPNsense: the five things to check before you buy, each linked to the list | Ready for the site (1 Dec 2026): the website chat's text, with legal's wording. Built at /hardware/choosing/ |

The same guide ships inside the Pazuzu download as `docs/GETTING_OPNSENSE.md`. It is written once, in Hanbi's working copy, and copied here; a change goes there first. It belongs before "Build your own Hanbi" finishes: a built box needs OPNsense on it before Pazuzu can set it up.

For the site: keep the numbered sources and the "checked on" date on the page, and the last line about the OPNsense trademark.

## Tiers

| Tier | Who puts it there | What it means |
| --- | --- | --- |
| Hanbi Certified | Hanbi, after running the certification test | Passed the public test on a unit Hanbi ran |
| Community tested | A contributor's result, reviewed by Hanbi | Someone ran the public test and sent a clean result |
| Known not to work | Anyone, reviewed by Hanbi | Tried and failed, with the reason and the version |
| Untested candidates | Hanbi, from research | Not yet run through the public test |

An untested candidate leaves `tier` blank. It moves to a tier once a run of the public test is on record.

A result comes as a pull request, or without GitHub: `template/result.txt` filled in and posted on r/hanbi_net with
the Hardware result flair, or emailed to feedback@hanbi.net. For a post or an email, Hanbi writes the entry. A
posted result is credited to the Reddit name (`by: u/name`); an emailed one is listed without a name.

Every Hanbi box runs the full public test before it ships, so it ships Hanbi Certified.

A home build is "built to the certified design". It becomes Community tested once its builder runs the public test and sends the result.

## Certification test

1. Runs OPNsense 26.7 or newer.
2. The Pazuzu wizard completes every stage, with no stage undone by a failed test.
3. Every service is up after a reboot.
4. More checks to come.

The badge names what was tested, for example "Hanbi Certified · OPNsense 26.7 · Pazuzu 1.0", and links to the device page. It means the box ran the test cleanly, never that it is secure.

- Only Hanbi grants it. It is never sold or traded for links.
- It is withdrawn when a release breaks the device, and the page says why and from which version.
- Makers and sellers may use it only with Hanbi's written permission, only for the exact model certified, always linked to its page, and must stop if it is withdrawn.

## Buy links

Every page with a paid link opens with this disclosure, near the links:

> Some links on this page are paid links: Hanbi earns a commission if you buy through them. A link never decides a device's tier. Hanbi also sells its own boxes built on hardware listed here.
>
> As an Amazon Associate I earn from qualifying purchases.

- Every paid link carries "(paid link)" right after it.
- A device a maker gave or lent Hanbi says so: "[Maker] gave Hanbi this unit for testing."
- Where the maker sells direct, that link comes first.
- Known not to work devices get no buy links.
- Untested candidates get no paid links.

## Build your own Hanbi

| Part | Spec |
| --- | --- |
| Protectli Vault | V1410: N5105, 4× 2.5G NICs, 8 GB RAM, 32 GB eMMC |
| 7-inch screen | GeeekPi 7-inch capacitive touch, 1024×600 |

The rest of the parts list is still being filled in.

Print files are licensed Apache-2.0, with this line beside them:

> Print files © 2026 Hanbi LLC, licensed Apache-2.0. The licence covers the files, not the Hanbi or Pazuzu names or logos. A box you print yourself is not a Hanbi box, and is not Hanbi Certified unless Hanbi certifies it.
