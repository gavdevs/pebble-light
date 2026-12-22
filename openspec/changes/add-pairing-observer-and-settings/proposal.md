# Add pairing observer and settings (P0)

## Why

Pebble requires a valid transport bond; LP3's system confirmation dialog can be absent. Before investing in protocol integration measure the target watch generation, SMP pairing variant, bond result and supported repair rather than assume retries will solve it.

## What Changes

Create `:tool` plus `:contracts`/early `:adapter` that prove libpebble3 source/composite compilation with current SDK and preserve GPL sources. Use SDK-0 for read-only radios, bond event observers/feature flags and signal/start limits; no alternate transport in tool. Real feed no pairing yet at P0 only known-band single attempt and minimum connectivity profile inspection.

## Requirements/Users

Setup display model/profile generated from actual watch discovery; statuses: bluetooth/permission, device-select, GATT/Trigger, OS bond missing/needed, observed just-works, PIN, unsupported-system-only, bonded, timeout/cancel. Offer supported PIN with `setPin` if safe; attempt settings.com.lightos dialog via GetVersion; instructions for optional one-time ADB manual repair rather than silently switch AOSP. MicroPebble can be separate baseline not app production.

## Out of scope

Background keepalive, notification content, full store/apps watch configs, Beeper, phone calls/SMS, root/hiding consistency, firmware flashing or automatic OS manipulation.

## Acceptance

Early tool+adapter build with tests and exact pin. Hardware logs classify target bond variant and actual success/failure; both no dialog/error labels reasonable; current-watch matrix states generation+OS. Any code-based pairing shown only if actual permit. Outcome determines whether P1 is SDK-app workable or manual tier needs explicit owner agreement.
