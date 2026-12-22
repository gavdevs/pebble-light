# Pebble Light — project and agent contract

Pebble Light is a Pebble smartwatch companion for the Light Phone III: trusted pairing diagnostics and hand-off, PPoGATT/Classic link, watchfaces/apps from the Core and Rebble stores, watch settings, phone notifications with safe supported actions. It uses the UI in `gavdevs/light-sdk` and the protocol from libpebble3/microPebble where licensing permits.

## Current status

Planning only. No phone-connected device was present during planning (`adb devices` was empty), so every pairing variant, watch compatibility, background link and notification-access claim remain unverified until device acceptance. No build exists.

## Boundaries and licensing

- Application and libpebble3-derived protocol integration are **GPL-3.0**. Preserve libpebble3 attribution and version; source is pinned from `coredevices/libpebble3@7c25578` (review/release can advance it deliberately). Keep firmware/store assets third-party; do not publish PBWs in this repo.
- SDK is Gav's single MIT fork only. App-specific Pebble protocol stays here. Never merge GPL into the MIT SDK or drop SDK policy checks. Keep notifications/connected-device primitives app-neutral.
- No Open Watch/Beeper/Matrix integration is in v1: the owner explicitly postponed chats/fenleon bridging. SMS replies from watch to LightOS's default messaging app are excluded. Only RemoteInput/PendingIntent actions supported by the original notification app can be offered without special privileged permissions.
- Pairing firmware variants must be logged; do not play nine speculative pairing "fixes". Start with a GATT connection + read connectivity capabilities + trigger write, then `createBond()` using `pinAddress=true`, await success, then classify the missing dialog. `light_mode` and `app_process BLUETOOTH_PRIVILEGED` are diagnostic-only, documented one-time owner/adb probes, not production guarantees; never silently switch LightOS mode, cycle radios, inject a consent response, or disable security/pairing restrictions.
- Consumes `gavdevs/light-sdk` at an exact SHA. `:tool` is the SDK-plugin module, owns no unavailable runtime APIs. Shared connected-device and notification-forwarding APIs are exposed by the SDK. libpebble3 is used through an auditable app-side adapter/composite/source pin, not injected into the MIT SDK.

## Intended module boundaries

- `:tool` — Light/Kotlin/Compose monochrome and wheel-friendly UI, settings, browsing, ViewModels. No `BluetoothManager`, NLS service declarations or manual manifest overrides.
- `:contracts` — pure Kotlin metadata/display and command DTOs; unknown enum states across old/new watch models are preserved.
- `:adapter` — GPL Android/libpebble3 adapter behind the contracts, source/composite pin, and Appstore API client (Core preferred; Rebbe selectable).
- SDK :sdk — `connected-device` foreground service with lifecycle hooks; bonding logging/hand-off; sale/PIN answer only per documented app permission; rich notification stream with action metadata, RemoteInput reply callback, explicit grant and per-app consent/settings.
- Sometimes cheap embedded SD card/storage/storage Appstore cache belongs adapter; no unbounded firmware/PBW download. Do not include firmware updater in v1.

## Required non-functional behavior

- Explicit pairing state machine; no spinner claiming "connected" while system pairing dialog fails. Preserve emitted variant, reason code and bonded status.
- Never distort expected watch behavior: PBW is stored by the phone, **watch pulls** via AppFetch, no false "push completed" label. Pick a compatible PBW variant, verify manifest and CRC, download one release at a time and honor cancellation.
- Notification filtering uses user opt-in and app rules, supports per-app mute, excludes own/service-persistent notifications, duplicate events, group summary duplicates and DND. Forwarded notification identity survives reconnects, connection readiness reduces missed/duplicates. `RemoteInput` reply fills the exact original key and PendingIntent; no offer to reply to SMS without supported action.
- Recovery from watch/adapter/reconnect failure is bounded and visible. Start screen/settings remain useful without a bound watch. Files/deletion/clear-cache do not remove bond or vendor proof. Firmware flashing, health and call control, CDM boot exemption, calendar/music/weather are explicitly deferred.
- lp3 wheel/back returns always works; store images optional, monochrome & text-first. No desktop-first responsive copy.

## Gates

Unit tests contract/adapter HTTP fixtures (both real `pbw_file` URL shapes), build/distribution, `openspec validate --all --strict`, whole module `test` + `:tool:assembleDebug`, and WHOOP-independent checks do not leak into text/protocol. Serializing service/bonding requires hardware.

Owner-assisted hardware matrix begins with their exact watch (model/board/platform/PebbOS); only after variant capture/obtaining bond can app progress be called viable. Then repeat foreground+screen-off links, notification posted/action/replies, appstore live download and watch pull, pending/cancel/failed case and appstore error handling. Nothing is completed from gamepads/fixed Pixel emulation. Owner merges/releases only. No dispatch, new branch on SDK `main`, stash/reset or merging without explicit authority.
