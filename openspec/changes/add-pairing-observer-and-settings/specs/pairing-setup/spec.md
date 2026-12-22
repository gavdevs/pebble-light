## ADDED Requirements

### Requirement: Pairing follows generation-appropriate sequence
Pebble discovery/connect SHALL use libpebble3's connectivity+trigger+createBond order where required, not a generic createBond-first assumption.

#### Scenario: BLE-only target needs trigger
- **WHEN** read connectivity shows pinAddress/phone pairing support on real watch
- **THEN** trigger is written with pinAddress real security requirements preserved, then bond requested and transport outcome observed; until complete never claim paired.

### Requirement: Absent Android dialog yields truthful supported states
Loop? Pebble Light SHALL distinguish OS-only requests, PIN and just-works completions, time out with recorded variant/reason, UI shows selectable Repair without losing application or watch state.

#### Scenario: PASSKEY confirmation cannot be answered by ordinary app
- **WHEN** that platform variant is recorded and no commit dialog works
- **THEN** visible "manual system pairing required" plus version-tested setting path, no silent auto answer or green/connected label. Only owner-selected ADB instructions troubleshoot it.

#### Scenario: valid PIN required
- **WHEN** user supplies displayed PIN to the app
- **THEN** supported setPin response may complete request and await real bonded callback before proceed; variants other than supported are not run this way.

### Requirement: Adapter/source build is real and license-correct
P0 SHALL include a compiling thin adapter for pinned libpebble3 under GPL while `:tool` remains Light SDK-valid.

#### Scenario: code review of integration
- **WHEN** integration is reviewed
- **THEN** exact libpebble3/consumer version and source availability exists, no GPL moved into MIT SDK, and `tool assembleDebug` verifies claimed use in actual modules, not a theoretical source checkout.
