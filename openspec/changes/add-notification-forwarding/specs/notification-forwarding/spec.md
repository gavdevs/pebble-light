## ADDED Requirements

### Requirement: Forwarding requires explicit watch and app opt-in
Pebble Light SHALL preserve offline/not granted/no allowed filter status distinctly from "nothing right now" and never send confidential notification payload before grant and explicit allow-list.

#### Scenario: revoked SDK listener access
- **WHEN** grant is revoked or unavailable
- **THEN** report unavailable/permission to user and stop new queue data, retaining only non-content preferences. UI cannot falsely claim no new messages.

#### Scenario: app filter changed and DND
- **WHEN** an app filter or DND setting changes
- **THEN** suppression is enforced before watch emission with current filter setting, persistent notification/self/system summary filters honored; no observer actions disclosed to unrelated app.

### Requirement: Delivery and action identity survive reconnect safely
The pipeline MUST map stable post keys/actions through bounded inbox with epoch/queue cancellation, avoid parent/group duplicates and replay already-removed dbus messages as new.

#### Scenario: repeated reconnect same notification
- **WHEN** disconnected connection resumes and same active post exists
- **THEN** avoid duplicate active timeline instance or automatically mark sent again, removed events cancel pending actions and overflow reported capped.

### Requirement: Only native supported actions are offered
The system SHALL not infer remote reply to arbitrary chat including default SMS; on RemoteInput it SHALL fill original key and fire via SDK into owning application action if still valid.

#### Scenario: watch supported RemoteInput reply
- **WHEN** text supplied for exact action identifier/reply epoch
- **THEN** invoke original RemoteInput/PendingIntent through owning SDK and state only outcome; do not fabricate direct SMS/default messaging result.

#### Scenario: native SMS has no RemoteInput or message gone
- **WHEN** native SMS lacks RemoteInput or the message is gone
- **THEN** show unsupported/expired relative to the message and do not add hidden SMS permission/hardcode signal auto-send or presentation of generic Reply button.
