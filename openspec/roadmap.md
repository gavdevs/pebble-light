# Pebble Light roadmap

Planning only; all cards are blocked pending owner authorization. One shared SDK prerequisite (`SDK-0`) is implemented in the light-sdk repo, not independently modified by both app cards. `docs/PLAN.md` is the authoritative architecture and risk outline.

## SDK-0 — shared `add-connected-device`

New clean SDK branch/worktree preserving Gav's current unpublished WIP. Add minimum generic radio/service/bond-diagnostics and tool lifecycle. Make `GetVersion` fallback. P0 consumes an exact new SDK SHA. Notification-forwarding needs a decision after reading existing `app-access` vs libpebble3: do not run both listeners or duplicate deliveries.

## P0 — `add-pairing-observer-and-settings`

Establish repo/tool composite/scaffold and the pinned GPL libpebble3 app adapter connection shape. Setup screens and logs of bond request/variant/reason/state, Light Settings handoff/version fallback, open-failure state (including no-device/denied/no-UI), PIN-entry only where supported, manual instructions, and timeout/back-off. Device item is owner-led; connected device absent at plan time. Early `:tool` + `:adapter` build proves the source/composite dependency approach. This gate is needed before deep Pebble integration.

## P1 — `add-watch-connection-and-locker`

Adapter around libpebble3: target watch transport, state model, local known-watch/archival state, one service/transport owner, basic settings, clean cancel/failure. Do not reimplement standalone GATT or rely on CDM requiring unavailable dialogs. Watch profile/classic specifics progressive and marked unsupported until tested. No firmware/UI extras.

## P2 — `add-notification-forwarding`

Selecting the listener authority based on P0, user grant/persistence, per-app opt-ins, duplicate group filtering and DND. Forward local posts; map safe Android replies/RemoteInput, verify closed-loop two examples, bound queues and action identity through reconnect. SMS stub excluded; no claim LightOS becomes an SMS reply endpoint. Message redaction in logs.

## P3 — `add-appstore-watchapps-and-settings`

Core+Rebble store selection using hardware/platform, accessible lists/detail+cases of pending/offline, install PBW then AppFetch from watch and watch confirmation. HTTP fixture tests for relative/full URL, PBW variant and CRC tests from libpebble3. PKJS/config pages for compatible installations only. No application publishing/accounts/hearts.

## P4 — `add-recovery-and-community-release`

Lifecycle/power tests when continuing beyond one session, retry/reconnect/queue bounds, permission/reinstall/update preserve data+bonds, privacy diagnostics, UI accessibility/wheel, complete license/source notice, libraries source SHA. Sign and publish only after the owner reviews the exact candidate. Community submission material prepared, actual submission and publishing authorized separately.

## Deferred

SMS or Beeper/Matrix; Pebble watchapp; call/music/calendar, health, store login/hearts, firmware flash, store accounts, multiwatch privileged boot startup, advanced pin actions. No public release even for the above before hardware evidence.
