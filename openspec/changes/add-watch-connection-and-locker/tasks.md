# Tasks — P1

1. [ ] Create immutable UI-DTO contracts for connection/settings/watch status including unknown versions and errors; adapter provides no KMP Gradle dependency leak into tool.
2. [ ] Integrate selected libpebble3 WatchManager/known watch/transport; SDK one-service hosts callback; bond/machine model ownership one place. Do not use unrelated generic guarded Bluetooth calls in :tool.
3. [ ] Implement manual connection, stop/migrate watch/service restart only foreground permitted at this stage, bounded watch selection/backoff. Don't require system CDM dialog nor bonus permissions.
4. [ ] Surface honest connected/battery/model/firmware data only when delivered by the actual watch; read supported basic watch settings/properties. Unreadable configuration is ignored rather than inventing config keys.
5. [ ] Validate bonding state matches device as available; stop and repair broken handshake vs redelivery, disconnected queue clears. Save known identity, not sensitive logs.
6. [ ] Contract fake-adapter lifecycle tests, adapter/cache/service unit tests as applicable plus SDK-0 returned outcome; requested tool Debug build tests.
7. [ ] Device owner: real watch manual connect screen-off/reopen/disconnect/reconnect preserve DTO truth; capture watch model/SDK changes build commit marks possibly manual-only. No done from base screenshot only.
