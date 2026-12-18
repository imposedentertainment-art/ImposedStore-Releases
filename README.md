# Imposed Store

Official production APK releases for Imposed Store, the Android app marketplace from Imposed Entertainment.

<details>
<summary>Latest production release: 2.4.8</summary>

- Version: **2.4.8**
- Version code: **52**
- APK: [Download ImposedStore-2.4.8.apk](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/download/v2.4.8/ImposedStore-2.4.8.apk)
- Release notes: [v2.4.8](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/tag/v2.4.8)
- SHA-256: `366c44332cc0325ad6670d876ade0d227e3570f373531ff00786307f96088963`
- Signing certificate SHA-256: `1B25C3955E5FA6334E0A12BC5AFD40E5FEC99573D8F71899B7F16BE8C82FE1AA`

</details>

## Catalogue sources

A **source is a publisher or catalogue provider**, not an individual application.

| Source | Listings |
|---|---|
| **Imposed Entertainment** | Imposed Store, the Imposed Entertainment app, ApexPulse and other first-party apps published under the Imposed Entertainment brand |
| **F-Droid** | Third-party applications from the official F-Droid repository |

Imposed Store, Imposed Entertainment and ApexPulse are app listings. They are not separate catalogue sources.

## Installation and update safety

Imposed Store uses Android's native installer. Before installation it checks the requested package and version, download integrity, and any publisher certificate pin supplied by the release manifest. Imposed Store's own production signing certificate is pinned independently in the app. Updates must match the installed app's signing identity or a valid Android signing-lineage successor; version downgrades are blocked.

F-Droid's signed repository index is verified against its pinned repository certificate. F-Droid APKs must have a digest authenticated by that index. When the index publishes an APK signer fingerprint, Imposed Store pins and checks that certificate as well.

Source labels record provenance only. They do not lock an installed app to one update source.

## 2.4.8 changes

- Fixes F-Droid HTTP 304 handling so verified cached indexes are reused correctly.
- Preserves cancellation through provider, download-verification and background-worker tasks.
- Requires a valid APK SHA-256 for every install source and a pinned publisher certificate for every Imposed release.
- Validates package IDs, release URLs, stable channels and complete official manifests before publication.
- Prevents incomplete official-provider refreshes from replacing the last complete catalogue.
- Binds GitHub asset digests to the exact APK URL selected from a release.
- Hardens offline catalogue cache size, corruption recovery and per-entry validation.
- Prevents duplicate downloads and validates retry metadata before starting another transfer.
- Keeps download progress and install states live while work is active; interrupted verification becomes retryable.
- Bulk-reads installed package versions and queries only tracked DownloadManager records.
- Replaces unmanaged manifest futures with structured concurrency and removes duplicate startup work.
- Memoizes catalogue shelves, categories and Library projections; caches installed app icons.
- Moves settings backup, cache sizing, catalogue persistence, APK file operations and file deletion off the UI thread.
- Improves Unicode and typo-tolerant search and sorts by Android version code.
- Fixes compact card density, haptic controls, action labels, status visibility, metadata layout and install-block explanations.
- Displays the real Imposed Store launcher icon in its catalogue listing.
- Adds regression tests for package validation, release digests, Unicode search, version sorting and stable-channel filtering.

## 2.4.6 changes

- Prevents partial provider failures from replacing the last complete catalogue snapshot.
- Serializes catalogue refreshes and protects the verified F-Droid archive and metadata from concurrent writes.
- Verifies newly downloaded F-Droid index signatures before replacing the cached trusted index.
- Applies bounded response sizes and request deadlines to catalogue networking.
- Requires first-party APK artifact digests and pinned publisher certificates before installation.
- Excludes test/preview first-party releases from the public catalogue.
- Keeps silent background update checks running when notification permission is unavailable and filters incompatible updates.
- Moves Device Intelligence package enumeration off the UI thread and removes repeated per-package metadata queries.
- Corrects offline catalogue cache accounting and reports update-check failures accurately.

## 2.4.5 changes

- Persists the authenticated F-Droid index and uses ETag/Last-Modified conditional requests, avoiding a full index download when the publisher has not changed it.
- Streams the signed index archive to disk and verifies the pinned F-Droid certificate before parsing.
- Fetches first-party app manifests concurrently, removing serial endpoint delays from catalogue refresh.
- Makes offline catalogue cache writes atomic and caps decompressed cache reads.
- Moves Imposed Studio installed-app and downloads-folder scans off the main thread.
- Removes the duplicate Imposed Store manifest fetch during startup and reuses the common catalogue pipeline for background update checks.

## 2.4.3 changes

- Clarifies Imposed Entertainment as the single first-party brand source; Imposed Store, the Imposed Entertainment app and ApexPulse remain separate app listings.
- Corrects Studio endpoint labels so app release manifests are not presented as catalogue sources.

- Defines exactly two built-in catalogue sources: **Imposed Entertainment** and **F-Droid**.
- Keeps Imposed Store, the Imposed Entertainment app and ApexPulse as separate app listings under the Imposed Entertainment brand.
- Normalises historical labels such as **Apex Pulse**, **ApexPulse**, **Imposed Store** and first-party repository names to the Imposed Entertainment source.
- Uses the same fixed publisher-source filters in Discover and Search.
- Clears staged signer-pin metadata on abandoned downloads and removes stale signer metadata when failed downloads are replaced.
- Adds regression tests for source canonicalisation and the fixed provider list.

The 2.4.1 publisher-verification improvements remain: first-party manifest signer pins, authenticated F-Droid index/digests, strict signer-set matching, package/version checks, signing-lineage checks and downgrade protection. Source remains provenance, never an update lock.

## Project and publishing

The private application source is maintained in `imposedentertainment-art/imposed-store`. This public repository contains production APK releases, the release manifest, workflow and release documentation only. Private application source is not published here.

The authoritative machine-readable release metadata is [latest.json](https://github.com/imposedentertainment-art/ImposedStore-Releases/blob/main/latest.json).


