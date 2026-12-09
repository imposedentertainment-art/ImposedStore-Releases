# Imposed Store

Official production APK releases for Imposed Store, the Android app marketplace from Imposed Entertainment.

## Catalogue sources

A **source is a publisher or catalogue provider**, not an individual application.

| Source | Listings |
|---|---|
| **Imposed Entertainment** | Imposed Store, the Imposed Entertainment app, ApexPulse and other first-party apps published under the Imposed Entertainment brand |
| **F-Droid** | Third-party applications from the official F-Droid repository |

Imposed Store, Imposed Entertainment and ApexPulse are app listings. They are not separate catalogue sources.

## Installation and updates

Imposed Store uses Android's native installer. Before installation it checks the requested package and version, download integrity, and any publisher certificate pin supplied by the release manifest. Imposed Store's own production signing certificate is pinned independently in the app. Updates must match the installed app's signing identity or a valid Android signing-lineage successor; version downgrades are blocked.

F-Droid's signed repository index is verified against its pinned repository certificate. F-Droid APKs must have a digest authenticated by that index, and the downloaded APK is checked against it.

Source labels record provenance only. They do not lock an installed app to one update source.

## Production build request

The private source repository is `imposedentertainment-art/imposed-store`. Production builds are performed by the workflow in this public release repository. Only the signed APK, release manifest, workflow and release documentation are published here; private application source is not included.

**Requested release:** Imposed Store 2.4.0 · version code 44.

This README update requests the production workflow to build, verify and publish the current private `main` branch after removing Android-framework JSON calls from local unit tests. The release manifest (`latest.json`) is the authoritative source for the currently published version, download URL, SHA-256 digest and signing certificate fingerprint.
