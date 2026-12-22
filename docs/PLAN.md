# Pebble Light engineering plan — watch companion on LP3

**Revision:** planning only — 2026-12-22. **Repository:** `gavdevs/pebble-light`; app id `dev.loosewire.pebblelight`; GPL-3.0. **No execution begun.**

## 1. Architecture choice

Use **libpebble3** as the GPL watch stack rather than porting a 231k-line multiplatform codebase to satisfy a dependency scan. Combine it with a small UI and neutral protocol contracts on the MIT Light SDK fork. This gives us tested BLE/Classic PPoG packet layout, pairing order, timeline notifications/actions, locker/AppFetch, PBW/PKJS parsing and firmware compatibility without repeating a second Pebble companion app.

The SDK contributes what it alone should own: the generated manifest/capabilities, foreground connected-device application lifetime, bond-observation/variant diagnostics, LightOS Bluetooth hand-off fallback, and a notification-forwarding interface. It does not absorb GPL code. The adapter can use pinned `libpebble3` via a source/composite checkout and an app-side facade; tool code never imports its Android/KMP dependency graph. Exact includeBuild/module wiring is an artifact of P0 and needs a real Gradle compile, not a document-only claim.

```
SDK connected-device service + bond observe + notification access
   → app :adapter (GPL, pinned libpebble3 transport/timeline/store parsing)
       → WatchManager + PPoG / Classic support (watch model decides)
       ↔ locker/AppFetch/PutBytes and RemoteInput/PendingIntent
   → :contracts DTO and errors (Android/pebble-free)
 → :tool Compose screens, ViewModels and user settings
```

Extension to SDK `connected-device` exposes a host lifecycle and reason-coded bond state; it does not force libpebble3's transport through a second BLE implementation. This separation prevents parallel GATT queue owners. `notification-forwarding` is independent from the radio but shares opt-in install/support docs. `app-access` (already in fork) can be evaluated for the grant UI/active-posts; expand deliberately if full actions/reply need a new listener rather than weakening it.

## 2. Scope and prioritization

1. **Pairing and link:** discover/read connection to a Pebble, read connectivity record, write correct trigger (BLE-only devices), `createBond()`, observable bounded/reason-coded state. Foreground keepalive when enabled; screen-off proof before promising auto reconnect.
2. **Selected notifications:** per-app opt-in filters, title/body grouping/dedup, supported watch actions, exact original RemoteInput replies when present. No export of secrets into logs.
3. **Store and locker:** Core and Rebble feeds, title/developer/platform/version metadata, monochrome-friendly labels, search/basic paging, watched current watch filter. Both relative and absolute PBW URLs. Cache/PBW validation/CRC from libpebble3. A watch is shown installing until the watch locker confirms.
4. **Settings/watch integration:** basic Pebble settings and config pages. PKJS is incorporated because installed faces may need it. Screen uses text-first navigation; watch config may be a small browser surface only when third-party HTML demands it.
5. **Deferred:** store accounts/hearts, health, weather, music/calendar, phone-call control as privileged, firmware update/recovery, advanced reminder/voice, Beeper/Matrix/fenleon or bespoke watch app, SMS send. These must not leave dead UI menu items.

## 3. Evidence inventory → requirements

| Finding | Consequence |
|---|---|
| libpebble3's `PebblePairing` writes trigger address-pin then bond; Go feature flags default `pinAddress=true, phoneRequestsPairing=true` | Never skip the GATT↔connectivity ↔trigger sequence for BLE-only devices. First run measures actual variant. Normal app may answer PIN, cannot silently accept consent/passkey |
| LightOS missing system pairing dialog is platform defect; AOSP permission controls unavailable | User sees step-by-step bond guidance; dedicated Settings hand-off checked with SDK `GetVersion`; `light_mode` is not modifyable by the app; ADB fallback is optional one-time instruction not UX completion |
| New Core (flint/emery/gabbro) and Pebble2 Diorite are BLE-only; classic Aplite/Basalt/Chalk use RFCOMM | Verify exact Gav platform first; implement Classic behind feature flag against source, do not demand all generations before v1. No third-party L2CAP sockets |
| libpebble3 offers a full notification listener and RemoteInput action firing | Do not build a parallel notification stream unthinkingly: compare existing fork app-access constraints with its needed adapter; one SDK or libpebble3 service must own after grant, not both |
| Grant is by Settings/user or ADB `cmd notification allow_listener` | First setup includes real grant detection and exact one-time command reasonably chosen, no silent claiming of success |
| Store list is public; Core and Rebble base URLs verified in research | Integration follows Core source/hardware, Rebble optional; both handle full URLs and relative `/api/assets/pbw/`. Test source fixtures and real download separately |
| Watch pulls PBW in `AppFetchRequest`; no direct "push" | UI vocabulary: Save/Install → waiting for watch → installed. Include static local PBW file later only if needed; no release PBW cross-platform blob test |
| MicroPebble (15.4k) and stoandl show UI/plugin architecture, both GPL | Reuse under GPL with NOTICE; no time spent rebuilding protocol. Config PKJS reuses libpebble3 modules. Beeper concept remains backlog, not planned spec |

## 4. Pairing decision path (first hardware gate)

**Inputs:** Gav's exact Pebble model (`WatchType`, board, PebbleOS), connected LP3 serial, currently existing bond state; developer state enabled, no disruptive re-pairing attempt of working watches without approval.

1. Clear nothing and use only unused/test watch item. Record active bond and log event extras+reason; preserve a repair path.
2. Listen for pairing events using an SDK service (not tool) and scan one expected service/name. Hardware capability use → bond trigger → ask. Capture `EXTRA_PAIRING_VARIANT` (`PIN=0/PASSKEY=1/PASSKEY_CONFIRMATION=2/CONSENT=3/...`) and `BOND_STATE_CHANGED` reason.
3. `PIN/PIN_16_DIGITS`: an explicit user display + PIN entry and `setPin()` may be acceptable. No automatic code injection, as let Going pattern works. Unavailable dialogs are still distinguished from bad code.
4. Just works/address pin: accept normal system async bond if it completes. No prompt needed.
5. System-only responses: app itself reports **manual system pairing required**, includes a settings hand-off if real, and instructions for optional ADB troubleshooting. `light_mode 0` + AOSP Settings test is owner-performed, temporary and restored. `app_process` is not the product pairing path until independently demonstrated safe and repeatable.
6. If true app‑normal bond completes, continue WatchManager; if stricter firmware requires ADB, document that installation support tier honestly and do not hide it.
7. Validate baseline with microPebble upstream first when possible—if that fails in a clean stock app, debugging the new UI is not the experiment.

This resolves the exact described failure loop: start app → watch check → wait for nonexistent phone checkbox → retry LightOS settings → confirm watch then finish phone side. The implementation must select/mirror the actual state, not just retry settings forever.

## 5. Lifecycle and privacy

SDK declares `FOREGROUND_SERVICE_CONNECTED_DEVICE`; the service hosts one watch connection state. Opt-in auto-start on boot is out until app usage proves it necessary and Android authority can be obtained (CDM/boot conditions are not guaranteed). Use microPebble's connected-only FGS approach; no false promise of indefinite reconnect with LightOS's settings.

Store/PBW tools cannot read unrelated files beyond needed storage/provider access. Notification filter libraries can process messages locally; one summary packet per grouped event. Prevent duplicate summary+children, duplicate reconnect delivery and service self-noise. Show and honor DND policy. For replies, callback target is uniquely identified with per-connect epoch, fill actual result key, define unsupported/failed/expired. Do not offer contact details/GPS or collect analytics.

Log only docs that owner deliberately exports, no passive message bodies or credentials. Appstore browsing carries standard UA and internet errors, never downloads on metered auto-update. Local caches bounded and cancellable.

## 6. Screens

- **Watch overview** — current model/firmware/battery/connection, last seen, one Connect/Repair button, meaningful pairing text.
- **Set up** — prerequisites, permission/notification grant, select watch, observable bond state, actionable repair. Keep accessible when halfway through pairing.
- **Notifications** — watch forwarding enabled, app list and per-app mute, DND choice, reply-supported state.
- **Apps & faces** — hardware-scoped tabs Watchfaces/Apps, Core/Rebble selected, download/installed/current/upgrade states, title+developer+size. Details includes possible PKJS settings.
- **Settings** — auto reconnect once supported, visibility, clear downloads (not bond), diagnostics export/privacy, ACK/licenses.

No requirement to make the full store or settings interaction browser-hosted; Home UI and common controls must work on the phone. Browser only for the watchapp's own config pages.

## 7. Cards/spec milestones

| ID | Change and repo goal | Exit proof |
|---|---|---|
| **SDK-0** | Shared `add-connected-device` primitive plus local notification-forwarding evaluation/implementation | Tested generated generated manifest + service tests + firmware-neutral bond logs; pinned SHA |
| **P0** | `add-pairing-observer-and-settings`: bluetooth permissions/SDK bond state, GetVersion/fallback, repo UI skeleton/scaffold, reproduce pairing on target device, adapter integration build early | Watch platform/firmware/bond/variant evidence, usable debug+UI build. No promise beyond observed cases |
| **P1** | `add-watch-connection-and-locker`: GPL adapter, WatchManager integration, bounded FGS, feature-disable Classic, per-watch known-device persistence, real watch set-up/settings | Real paired watch connects own Transport, no duplicate owners; basic watch settings, fails closed clean. Test contracts and adapter build |
| **P2** | `add-notification-forwarding`: exact per-app watcher→watch flow, action map and supported replies | At least two actual LP3 tool/system notifications with supported fields; supported RemoteInput reply roundtrip and refusal-safe SMS; screen off/reconnect |
| **P3** | `add-appstore-watchapps-and-settings`: store APIs/fixtures/download/locker, PKJS+config | Verified actual PBW API response URL variants; real download matches manifest; watch pulls/installs and opens settings, cancel/limit states |
| **P4** | `add-recovery-and-community-release`: power/lifecycle/notification dedup, permission grants/privacy, alpha signed source release | Owner-driven LP3+watch checklist, upgrade preserves data+bond, reproducible artifact sum/checksum and known-limits docs. Listing/submission only owner action |

All are blocked until owner authorizes implementation; P0 cannot assume phone connected (it was absent during planning). Runtime estimates intentionally avoid a fabricated multi-week calendar. SDK changes and app changes each have independent gate/review.

## 8. Out of scope and risks

SMS reply to native LightOS remains excluded; a notification's own RemoteInput/action is the only reply family. No Beeper in v1. No patched Android/system radio, root, hidden privileged command, monitoring/injecting unrelated messages, automatic boot exemption or battery bypass, no store logins, no second full Pebble transport in :tool. Use current libpebble3 with review for feature work; a conflict with GPL/SDK policy means app-side adapter, not editing license.

Uncertainties not resolved by a spec: target watch SMP, CDM dialog behavior, GATT behavior after LP3 screen off, notification listener grant UI on current retail, exact current libpebble3 version requirements on SDK 34, Android 14 FGS start-at-boot constraints and current PebbleOS firmware. Test all before any public stable claim.

**Acceptance:** There is no extractor/partly UI build called complete without phone+watch evidence. The plan intentionally allows an early review conclusion "works only with documented manual pairing on this model" or "blocked by SMP/LightOS"; both are valid gates rather than reasons to fabricate success.
