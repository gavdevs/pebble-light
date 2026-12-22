# Pebble Light

Pebble smartwatch companion for Light Phone III, using `gavdevs/light-sdk` for the interface and lifecycle, and libpebble3 for the watch protocol.

**Status: planned only. No APK, working pairing, or hardware test exists.** See the [engineering plan](docs/PLAN.md) and [OpenSpec roadmap](openspec/roadmap.md).

## Target scope

Diagnose and complete pairing where Android permits it (including LightOS pairing hand-off), connect and keep a bounded watch link, show watch status/settings, browse and install compatible watchfaces/watchapps from both public appstores, and forward selected phone notifications. Replies use only a notification's own RemoteInput/PendingIntent; LightOS SMS bridging is explicitly postponed, and no chats/fenleon or Beeper integration is promised.

GPL-3.0 because the protocol adapter derives from libpebble3/microPebble. The SDK additions stay app-neutral in Gav's MIT fork. Sideload distribution first; stock Light hosted Tool Library submission is not assumed possible before an upstream-SDK discussion.

## Hardware prerequisite

Pairing is the first gate, not a UI polish item. The LP3 has no working AOSP pairing prompt; the watch's SMP variant decides whether PIN can be answered or an owner-assisted AOSP Settings/ADB route is needed. The plan records diagnostics and honest unsupported states rather than promising firmware-independent success.
