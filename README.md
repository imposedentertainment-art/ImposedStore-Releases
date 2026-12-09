# Imposed Store

Official production APK releases for Imposed Store, the Android app marketplace from Imposed Entertainment.

<details>
<summary>Latest production release: 2.4.2</summary>

- Version: **2.4.2**
- Version code: **46**
- APK: [Download ImposedStore-2.4.2.apk](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/download/v2.4.2/ImposedStore-2.4.2.apk)
- Release notes: [v2.4.2](https://github.com/imposedentertainment-art/ImposedStore-Releases/releases/tag/v2.4.2)
- SHA-256: `b4a798f72382fe8604bde33260a99bfeba6455c9105a45237c29d09a8d5e56a9`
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

## 2.4.2 changes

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


## Production build request

The private source repository has merged Imposed Store **2.4.3** (version code **47**). The production workflow should build and publish this version using the existing production signing key. This request does not authorize publishing private source code or changing the signing identity.
