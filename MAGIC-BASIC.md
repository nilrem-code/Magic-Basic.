# Magic-Basic — Android

Derived from Forge (GPL-3.0; see LICENSE and original README.md). Not affiliated with Wizards of the Coast.

## Requirements
- Installed footprint <= 10,000,000,000 bytes including APK, extracted assets, card images, saves and caches.
- Preserve all tracked card definitions, rules, AI and offline game modes.
- Source repository nilrem-code/forge must never be modified.
- Build with the existing Maven Android module and Java 17; manifest minSdk 26, targetSdk 35; SDK build tools 35.0.0. Original README recommends Android 11 and 6 GB RAM.

## Acceptance tests (pending)
- Install alongside Forge without package/provider/storage collisions (new package io.github.nilremcode.magicbasic configured; verify final APK before installation).
- Prepare all required local resources, then cold-start in airplane mode; no mandatory update or network prompt.
- Play AI duels, Commander, Draft, Sealed, Cube, Quest and Adventure; save and reload.
- Compare card definitions against imported baseline 69805a3719e692b76a2b4c6047bc904a56740b5f.
- Measure actual installed footprint and verify image cache growth stays within budget; prefer reducing image size to removing cards.
- Verify no automatic telemetry or upstream updater requests. Network permissions remain until startup/resource paths are audited.
- Preserve original licenses and attribution; verify redistribution rights for externally acquired artwork separately.

## Current changes
Android launcher label Magic-Basic; Sentry manifest automatic initialization and default PII disabled, DSN cleared. No compilation or runtime test yet. Package ID and storage paths changed; require build and runtime verification.

## Phase 2.3 follow-up
- Maven APK profiles use io.github.nilremcode.magicbasic (dev suffix for dev profile); Java package remains forge.app. Provider authorities isolated.
- App-specific external files directory with internal fallback; default data and cache roots follow this directory. Uninstall removes app-specific saves: export backups before uninstall.
- Android upstream APK update check skipped; existing usable resources can load without resource update. Fresh installation still needs resources; offline resource bundle and validation are pending. Optional network features remain.
- No card definitions, AI, rules or license files changed in this follow-up. No APK compilation or size measurement performed.
