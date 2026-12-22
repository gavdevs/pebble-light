## ADDED Requirements

### Requirement: Single service owns bounded watch connection
Exactly one adapter/service SHALL own transport state and lifecycle per watched device, prevent parallel connect actions, provide cancellable connect/stop and derive actual state from emitted native callbacks.

#### Scenario: repeated Connect press during pending
- **WHEN** second action arrives
- **THEN** no second negotiation/PPoG/GATT queue opens; notify pending/cancel state with original outcome.

#### Scenario: watch transport dies or app process resumes
- **WHEN** transport dies or the app process resumes
- **THEN** notify the last actual connection/DTO state and allow at most bounded selected repair; don't pretend perpetual autoconnect after process kill without startup proof.

### Requirement: Watch metadata and settings are native-compatible
Loop? Pebble Light SHALL persist known-watch identity and display only actual device model/features/read/config properties accepted by libpebble3 and approved spec.

#### Scenario: unsupported old model or firmware config
- **WHEN** unknown enum/unsupported setting received
- **THEN** keep default safe no-edit and visible not supported; no throw/empty text/crash remote config loop.

### Requirement: UI and GPL adapter remain separated
Tool module SHALL observe contract models and actions only, without importing libpebble3/KMP/NotificationListener/GATT internals.

#### Scenario: `:tool` verification
- **WHEN** `:tool` verification runs
- **THEN** SDK plugin own tests and build validate allowed modules, all watchframework calls remain SDK or app adapter by recorded boundary and source archives include GPL obligations.

### Requirement: Connection acceptance distinguishes foreground from background
No screen-off session SHALL be claimed merely because in-foreground `WatchManager` connects.

#### Scenario: Owner test with screen off/Pebble alive
- **WHEN** app stage performing lifecycles
- **THEN** record exact service notification/runtime delivery/connection logs plus auto-restart restrictions. If fails normal background promise stays off, usable manual-only mode remains truthful.
