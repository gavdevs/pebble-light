# Add notification forwarding and supported actions (P2)

## What

Using SDK-1 single listening authority, service adapter will map phone status events to libpebble3 timeline notifications. Per-app allowlist default off/select, offline state/reconnect dedup/ignoring group summaries; filter foreground noise. Provide libpebble3 notification action identity and RemoteInput reply path for actual supported actions. UI minimal messages app names/settings/status, local only.

## Out of scope

 NotificationHistory server, read other apps after revoked, Beeper/Matrix/Chats integration, messages/sms via SMS permissions/default role, photo capture/calls/musics/voice reply/forecast/financial.

## Acceptance

Debug seeds cannot prove phone-only: at least two actual LP3 posts (including LightOS/chats/ or tool trustworthy posts), exact allowed muted app and group/dismiss state. Rerender no double images. One supported RemoteInput reply acknowledged only handoff to owning app lifecycle. Expired actions no crash/MessageFull generic reply.
