# Tasks — P0

1. [ ] Scaffold Light SDK shell/lighttool.toml `dev.loosewire.pebblelight` app/core contract modules; pin exact SDK-0. Building pinned libpebble3 source/composite adapter baseline AND `assembleDebug` is required. No :tool unresolved Android imports or metadata hand manifest.
2. [ ] Read/watch select by profile with legacy-generation flag; write/read connectivity info only through libpebble3 planned order if prima facie supported. Capture actual `WatchType/platform/PebbleOS`.
3. [ ] Implement SDK bond event/status types AND instructions with state, event-reason/retry/cancel/curr ongoing statuses. No background autoconnect.
4. [ ] Normal legal pairing path: trigger if needed, `pinAddress=true`, bond request, just-works or explicit PIN; system-only response becomes specific manual state. No `setPairingConfirmation`, scanning broad data, light_mode switch, app_process privileged side-effect.
5. [ ] Version-checked openBluetoothSettings fallback; setup instructions include why phone dialog often absent and how current platform can be manually paired. Don't alter OS flow without explicit owner-approved probe script.
6. [ ] Optionally prepare documented owner-run ADB baseline (inside docs only, never invisible app operation) comparing microPebble/target watch if initial bond fails; no safety toggles without conversation.
7. [ ] Unit/screenshot tests, whole build/licenceNotice/sourcePath audit and strict OpenSpec. Owner-assisted target watch logs, actual success, labelled `LIMITED/ADB ONLY` not fake. Decide listener 1 authority with SDK-1 plan from app-access vs libpebble3 and record before P2.
