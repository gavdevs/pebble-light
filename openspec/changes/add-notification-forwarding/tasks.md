# Tasks — P2

1. [ ] Consume SDK-1 official app-neutral typed actions; confirm listener authority owned once, no double libpebble3 listener merged/orphaned. Grant detection and resuming empty list not confuse failure.
2. [ ] Add per-app configs default disabled until user opts them in (plus initial approval); per app proof/mute and DND defaults, don't retain actual message content constant logs.
3. [ ] Map SDK events→adapter bounded local queue→libpebble3 TimelineNotification (stripping unneeded bitmap/type refs); ID+connect epoch to action mapping, dedup post/remove/resume and group child handling.
4. [ ] Implement ordinary Safe action (by ID) and original RemoteInput reply; watch UI tells supported/rejected case, no built-in sendSMS route. No text notification content by logcat/no exception echo.
5. [ ] Unit tests mapping/actions/remote reply/expired/cancel/disconnect/retry queue overflow/typing malformed paired watches; actual permissions/revocation no assumption empty=granted.
6. [ ] Physical owner gate: at least two real LP3 notification apps plus muted case; forwarding not doubled/reconnect; supported reply one roundtrip and unsupported action explicit failure. No native SMS receipt fakery.
7. [ ] Build strict/license/gates and record owner evidence. Revoke/dismiss doesn't erase any existing native preview outside known app rules.
