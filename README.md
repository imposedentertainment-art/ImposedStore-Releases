# Imposed Store

Official production APK releases for Imposed Store, the Android app marketplace from Imposed Entertainment.

<details>
<summary>Latest production release: 2.4.1</summary>

- Version: **2.4.1**
- Version code: **45**
- APK: [Download ImposedStore-2.4.1.apk](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/download/v2.4.1/ImposedStore-2.4.1.apk)
- Release notes: [v2.4.1](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/tag/v2.4.1)
- SHA-256: `3a729d57645c0837929699fcdac94b269312351bb000c3b792b4a816ce73478f`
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

## 2.4.1 changes

- Consolidates first-party apps under the single **Imposed Entertainment** catalogue source.
- Keeps Imposed Store, Imposed Entertainment and ApexPulse as distinct app listings.
- Adds publisher certificate pin checks from release manifests, including first installs when a pin is available.
- Publishes verified signing-certificate fingerprints for the current Imposed Entertainment and ApexPulse releases; reads F-Droid signer fingerprints from its signed index when present.
- Requires an authenticated SHA-256 digest for F-Droid APK installs and verifies the F-Droid signer fingerprint when the signed index provides it.
- Prefers the official Imposed Entertainment release when duplicate catalogue entries have the same Android version code.
- Tightens pinned signer matching to reject unexpected multi-signer APKs.
- Shows publisher trust and release provenance in app details and install review.
- Improves resilience when one catalogue provider is unavailable and makes update notifications open the app.
- Removes obsolete source-lock state. Source is provenance, not an update restriction.

## Next production release request

Imposed Store **2.4.2** (version code **46**) is merged into the private source repository and ready for the production workflow.

Release changes:
- Canonical source filters: **Imposed Entertainment** and **F-Droid** only.
- Imposed Store, the Imposed Entertainment app and ApexPulse remain individual app listings under the Imposed Entertainment brand.
- Legacy source aliases such as **Apex Pulse** are normalised to the brand.
- Download retry/discard paths clear stale publisher-certificate metadata.

## Project and publishing

The private application source is maintained in `imposedentertainment-art/imposed-store`. This public repository contains production APK releases, the release manifest, workflow and release documentation only. Private application source is not published here.

The authoritative machine-readable release metadata is [latest.json](https://github.com/imposedentertainment-art/ImposedStore-Releases/blob/main/latest.json).
