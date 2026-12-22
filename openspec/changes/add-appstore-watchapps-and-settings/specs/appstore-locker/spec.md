## ADDED Requirements

### Requirement: Store catalog must match connected watch hardware
Pebble Light SHALL identify source name/version/platform and filter or validate downloads for compatible hardware, even as catalog contains multiplatform assets.

#### Scenario: List by connected watch platform
- **WHEN** Core is chosen and hardware=connected `WatchType` identifier
- **THEN** fetch actual public watchfaces/watchapps query with that identifier, readable title/dev/status and no silently reuse other platform invalid matches.

#### Scenario: both relative and absolute pbw_file observed
- **WHEN** API returns full `https` URL versus `1.2.3/uuid.pbw` relative
- **THEN** resolve relative beneath same API `/api/assets/pbw/`; download valid zip only with HTTP result and errors not cached as app.

### Requirement: Install completion means watch received app not only download
Pebble Light SHALL parse PBW, validate platform and resources/CRC with libpebble3, put in cache/Locker, await watch fetch/watch confirmation before marking installed.

#### Scenario: cache phone finishes but watch offline
- **WHEN** phone caching finishes while the watch is offline
- **THEN** display Saved/Pending install, not Installed. When watch reconnects, AppFetch supplies exact compatible variant; wait for actual library-installed lock confirmation status.

#### Scenario: wrong variant, CRC, network cancel
- **WHEN** the variant, CRC, or network transfer is invalid
- **THEN** reject without corrupting prior installed Locker state, remove or quarantine partial same version; retry user controlled not unexpectedly data consuming.

### Requirement: Supported PKJS settings can be edited on phone
A bundled third party application with supported PKJS SHALL obtain its library-driven config page and state bridge; unsupported config reports safe unsupported not endless loading.

#### Scenario: legacy close WebView callback
- **WHEN** config posts `pebblejs://close#settings`
- **THEN** route through PKJS triggerOnWebviewClosed without arbitrary code execution from Light SDK runtime or saving credentials to plaintext logs, display saved result after actual outcome.
