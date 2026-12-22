# Add appstore, watchapps and setup-pages (P3)

## What

Core first and optional Rebble API + hardware filters: browse Watchfaces/Apps, basic pagination/text-search supported existing public endpoints if available (no API key invented), cache/download release, verify PbwApp/compatible platform, place in libpebble3 Locker and let watch pull via AppFetch. For PKJS apps expose config WebView from existing bridge with JS runtime check. Local downloads cancel/pause/offline honest multiple progress states.

## Out of scope

Store auth/hearts/publish/ratings/write API, custom server proxying store, update all in background, firmware PBZ, transport of third party PBWs unrelated to device, create own PebbleWatchApp, paid websites login. Device-side app run-time/PBTK no provider fake.

## Acceptance

Fixture parse both real `pbw_file` URL shapes, relative `/api/assets/pbw/`, hardware mismatch error, IA failures/pause/cancel, expected download checksum/Pbw metadata. Real Core+Rebble list and one actual compatible PBW installation/watch confirmation. AppStore screenshot content only if credslicense allowed repo doc no PBW binary.
