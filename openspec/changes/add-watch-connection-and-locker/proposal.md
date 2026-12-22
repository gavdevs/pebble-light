# Add watch connection and locker (P1)

## What

A bounded adapter facade around pinned libpebble3 manages supported target transport, per-known-watch metadata, status, low resource retention, basic settings/configuration and SDK-connected-device service lifecycle. all :tool state via pure Kotlin contract, no multi consumer. Watch known settings supported by library later surface label/time support explicit.

## Out of scope

New full protocol/WHOOP, phone-forward/Action, store auto-updater, flash/recovery, health/calls/calendar/music/CDM append/getBluetooth to SDK medium.

## Acceptance

Once P0 bond known, manual connect in foreground plus stop, app switch, desired screen-off observation; exact target watch stable session not vacuous known-watch persist. Cancellation rejects duplicate new ready. Tests contracts/caching/model/Version unsupported and `:tool:assembleDebug`; on older classic no hardware no supported claim.
