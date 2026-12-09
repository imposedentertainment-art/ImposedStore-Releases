# Imposed Store

Official production APK releases for Imposed Store, the Android app marketplace from Imposed Entertainment.

<details>
<summary>Latest production release: 2.4.0</summary>

- Version: **2.4.0**
- Version code: **44**
- APK: [Download ImposedStore-2.4.0.apk](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/download/v2.4.0/ImposedStore-2.4.0.apk)
- Release notes: [v2.4.0](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/tag/v2.4.0)
- SHA-256: `9fa097f96e8b5808edea4f3e87adb6c68c3b8eecbda9714b5448d344b014fb8c`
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

F-Droid's signed repository index is verified against its pinned repository certificate. F-Droid APKs must have a digest authenticated by that index, and the downloaded APK is checked against it.

Source labels record provenance only. They do not lock an installed app to one update source.

## 2.4.0 changes

- Consolidates first-party apps under the single **Imposed Entertainment** catalogue source.
- Keeps Imposed Store, Imposed Entertainment and ApexPulse as distinct app listings.
- Adds publisher certificate pin checks from release manifests, including first installs when a pin is available.
- Requires an authenticated SHA-256 digest for F-Droid APK installs.
- Tightens pinned signer matching to reject unexpected multi-signer APKs.
- Shows publisher trust and release provenance in app details and install review.
- Improves resilience when one catalogue provider is unavailable and makes update notifications open the app.
- Removes obsolete source-lock state. Source is provenance, not an update restriction.

## Production build request

The private source is now **Imposed Store 2.4.1 · version code 45**. This commit requests the production workflow to build, verify and publish that version.

## Project and publishing

The private application source is maintained in `imposedentertainment-art/imposed-store`. This public repository contains production APK releases, the release manifest, workflow and release documentation only. Private application source is not published here.

The authoritative machine-readable release metadata is [latest.json](https://github.com/imposedentertainment-art/ImposedStore-Releases/blob/main/latest.json).
