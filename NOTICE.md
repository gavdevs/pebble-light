# Third-party provenance — planning baseline

Pebble Light's protocol/transport integration is intended to use `coredevices/libpebble3` under GPL-3.0, with `matejdro/microPebble` as app-pattern reference. Source/composite baseline evaluated: libpebble3 `7c25578` (2026-12-18), microPebble `6c5c73c` (2026-09-02).

Keep corresponding full source and notices with any actual vendored source. Pin a public source SHA and update its line/material version in the release document. `stoandl` is GPLv3 and only informs deferred plugin architecture, not included code. No PBWs/watch faces/assets.
The shared gavdevs/light-sdk is MIT; no GPL implementation is integrated into that SDK repository or its client. Host store API does not confer rights to republish third-party watch faces as repository assets.

See docs/PLAN.md and linked source references for all expected boundaries. SPDX license of this project: GPL-3.0-only.
