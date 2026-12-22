## ADDED Requirements

### Requirement: Radio and store resources have bounded user controls
Pebble Light SHALL let user stop active watch connection and downloads, clear cached appstore files without deleting pairing, and avoid infinite service restart/notification requeue on failure.

#### Scenario: offline watch with repeated reconnect failure
- **WHEN** retries exhaust or user stops
- **THEN** foreground service ends its active transport job/status, preserves selected watch and settings, and later user repair/retry works from clean queue.

### Requirement: Recovery and version upgrades do not silently destroy user state
Signed update on same source key SHALL keep compatible configuration and watch identity; incompatible exit observe actionable migration not silent clearing.

#### Scenario: notification grant revoked / new signed build
- **WHEN** feature resumes after access revoked then restored
- **THEN** explicitly indicate access needed before forwarding; installer doesn't cause accesses/grant/bond/data loss nor wipe preferences unless explicit deletion chosen.

### Requirement: Public candidate is source-linked and constrained to verified hardware
Candidate artifacts SHALL identify exact source, SDK and protocol pins and known pairing/replies/compatibility limits; a unit-tested watch family not tested physically is not advertised supported.

#### Scenario: prerelease verify
- **WHEN** owner reads report package/signature SHA256 and checks physical checklist
- **THEN** each claimed pairing/link/notification/store behavior has attached evidence and masked logs, while unknown hardware/background stage is explicitly not verified.

#### Scenario: submission/portal
- **WHEN** the candidate is submitted to a portal
- **THEN** correct metadata describes fork only GPL source and sideload path, SDK built yes only true while no official hosted compliance claim; submission itself only owner at provided UI and not auto merge/approval.
