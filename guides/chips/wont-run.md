# What won't run OPNsense

Before anything else on these pages. Checked on 18 December 2026, against OPNsense 26.7.

- **ARM boards, such as the Raspberry Pi.** OPNsense is built for 64-bit x86 (amd64) only [1].
- **32-bit PCs.** The same reason [1].
- **Less than 3 GB of memory.** The installer needs 3 GB [1].

## Sources

1. OPNsense documentation, "Hardware sizing & setup": <https://docs.opnsense.org/manual/hardware.html>

Pazuzu is an independent tool for OPNsense. OPNsense is a trademark of Deciso B.V.; Pazuzu is not part of the OPNsense project and is not endorsed by Deciso.
