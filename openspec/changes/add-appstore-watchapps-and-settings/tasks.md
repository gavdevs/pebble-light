# Tasks — P3

1. [ ] Add store transport to adapter not :tool (Kor resolved only through non-scanned boundary with compat policy); model source, label,type/version/pbw_url/UUID/hardware/installed/current locators.
2. [ ] Implement Core and Rebble read list exact `/v1/home/...` hardware filters, collection paging URI, errors/retry. Search only public supported endpoint using its current actual credentials policy no invented secret; if absent UI omitted.
3. [ ] Handle response absolute full pbwURL and versioned relative keys under `/api/assets/pbw/`; enforce https/sources, maximum download size, bounded cache/normal storage paths, cancellation/resume limited.
4. [ ] Validate/link PBW via libP3 `PbwApp`, choose current watch code variant, CRC/manifest checks before cache+sideload; reject mismatch/partial/corrupted file. Do not claim "pushed" at phone done. Watch receives via request AppFetch then SetActive only when appropriate supported.
5. [ ] Expose Lightsimple app/list/details/installed/update/cancel/progress/empty work with wheel accessible snapshot progress and labels. `Settings` developer testify info useful.
6. [ ] Wire library PKJS and config page WebView bridge within adapter; receive pebblejsclose result, no external browsing, pending clear+error until callback. Sensitive page temporary off/on can be later.
7. [ ] Tests fixture endpoints full URL relative/invalid/hostplatform, cache/entries/AppFetch session failure/timeout; compile unit passes. Actual device owner installs one from Core and if reachable one from Rebble + settings roundtrip, verifies watch actual. Screenshot not download proof.
