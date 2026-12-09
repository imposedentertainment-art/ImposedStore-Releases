# ImposedStore-Releases

The official Imposed Entertainment launcher artwork is published here as `imposed-entertainment-icon.webp` for the Imposed Store catalogue.

Catalogue update 1.0.2: latest-release-only listings, official Imposed Entertainment and ApexPulse entries, app artwork, and the redesigned F-Droid-inspired interface.

Imposed Store 1.0.3 additionally deduplicates the same Android package across configured repositories, keeping the official Imposed listing or newest available package version.


Imposed Store reads the latest private-source build and publishes the signed APK here. The catalogue contains the built-in Imposed apps and community repositories; community F-Droid icons are resolved from each repository's index-v1 metadata.

Imposed Store 1.0.5 adds itself as a built-in updateable app and resolves F-Droid localized display names from index-v1 metadata.

Imposed Store 1.0.6 refreshes icons from installed Android packages, uses localized F-Droid metadata graphics, and presents Play Store-inspired app actions and catalogue rows. Installed apps show Open or Update instead of Install; duplicate active downloads are blocked.


<!-- Imposed Store 1.0.7 production build trigger: dedicated self-update settings, faster catalogue/icon loading, installer handoff, and source manager improvements. -->

<!-- Rebuild Imposed Store 1.0.7 after Kotlin compile fix -->

The private source repository publishes new production versions automatically through this release repository's build workflow. The current source version is 1.0.8.

Imposed Store production source has been updated to version 1.0.9 (versionCode 10). This commit requests the signed production build from the private source repository.

Retry production build for Imposed Store 1.0.9 after fixing the Android DownloadManager retry API.

Final feature-complete Imposed Store production source version: 1.0.10 (versionCode 11). Build and publish the signed APK from the private main branch.

## Imposed Store 1.0.11 (versionCode 12)

- Adds the Android update-install permission declaration and eligible no-user-action update requests through PackageInstaller.
- Adds an installation-permission status and settings shortcut.
- Verifies the downloaded APK package identifier against the catalogue entry before installation.
- Keeps Android's required confirmation flow for fresh installs and any update that is not eligible for silent handling.
- Preserves the existing application ID and persistent release signing key.

## Imposed Store 1.0.12 (versionCode 13)

- Expands app details with publisher and project links when supplied by repository metadata.
- Displays APK size, minimum Android API, architecture and release-channel information when available.
- Adds a permissions viewer for installed applications using Android package metadata.
- Adds explicit messaging when permissions cannot be inspected before installation.
- Improves repository metadata extraction for GitHub releases and F-Droid indexes.
- Keeps catalogue and preferences local; no account, database or hosted backend is introduced.

## Imposed Store 1.0.13 (versionCode 14)

- Replaces the old four-destination bar with a five-destination storefront: Home, Games, Search, Library and Settings.
- Moves source management into Settings rather than giving it a permanent primary navigation slot.
- Adds a prominent storefront hero and dedicated Games and Search destinations.
- Retains local catalogue data, saved apps, downloads and preferences.

## Imposed Store 1.0.14 (versionCode 15)

- Removes the custom repository feature entirely.
- Removes the Sources screen and its Settings entry.
- Keeps the built-in Imposed Entertainment, ApexPulse and F-Droid catalogues active and refreshable.
- Clears previously saved custom repository configuration so removed sources are no longer queried.
- Preserves local-only operation, the existing application ID and release signing key.


## Imposed Store 1.0.15 (versionCode 16)

- Consolidates matching Android package IDs across repositories while selecting the highest available version code, rather than always preferring a first-party listing.
- Shows the selected catalogue source and the installed source separately on app listings and app details.
- Records the repository used for installs performed through Imposed Store and reports it after Android confirms installation.
- Displays alternative repositories and their available versions without creating duplicate app listings.
- Improves installation failure explanations for blocked, incompatible, conflicting-signature, invalid and insufficient-storage cases.
- Retains APK package and signing-certificate verification before installation.


## Imposed Store 1.1.0 (versionCode 17)

- Major storefront UX refresh inspired by familiar app-store navigation patterns, without copying Google Play branding or layout assets.
- Bottom navigation is Home, Games, Updates and Library; Settings lives in the top-right control. Home clears active filters.
- Adds animated page transitions and robust icon loading fallbacks.
- Locks each installed package to the repository used for installation. A different repository cannot update or replace it; uninstall is required before changing sources.
- Enforces source lock, package identity, signing certificate continuity and downgrade protection again after download.
- Adds visible Updates destination, periodic background update checks (6/12/24 hours), startup-check preference and notification permission handling.
- Adds deletion for Imposed Store-managed downloads and an in-app cache cleanup control.
- Retains the existing application ID and persistent release signing key.


Build retry for Imposed Store 1.1.0 after resolving Kotlin compilation issue.


## Imposed Store 1.1.1 (versionCode 18)

- Retains APKs downloaded by Imposed Store in its app-managed DownloadManager area until deleted by the user.
- Shows download source and installation outcome in Library.
- Adds individual and bulk deletion for only Imposed Store-managed download records and files.
- Preserves app-private storage boundaries; no broad storage permission is requested.


## Imposed Store 1.1.2 (versionCode 19)

- Hardens the exported download-completion receiver to process only Imposed Store-tracked download IDs and exact HTTPS request URLs.
- Rejects APKs without a known Android package ID or catalogue source before installation.


## Imposed Store 1.1.3 (versionCode 20)

- Clearly labels newer releases found in other repositories without offering them as updates for an app locked to its original source.
- Explains that uninstalling is required before changing repositories and may remove local app data.


## Imposed Store 1.2.0 (versionCode 21)

- Adds typo-tolerant search across app names, summaries, package IDs, developers and categories.
- Adds catalogue sorting by recommended order, most recently updated, name, source and download size.
- Adds an installed-only filter, compact app-card density, accent colours and reduced-motion preference.
- Records the last successful catalogue refresh and adds local device/build diagnostics.
- Carries forward the existing screenshot galleries, release notes, app metadata, source-locking, signing verification, update-all, download management, cache controls and self-update flow.
- No database, accounts, custom repositories or hosted backend.


## Imposed Store 1.2.1 (versionCode 22)

- Adds an on-device catalogue snapshot for offline browsing after a successful refresh.
- Adds per-app update-alert exclusions and controls to resume notifications.
- Adds download-history filters for active, completed and failed downloads.
- Adds haptic-feedback preference and expanded local diagnostics.
- Retains source locks, package/signature verification, downgrade protection and the existing production signing identity.


## Imposed Store 1.2.2 (versionCode 23)

- Moves offline catalogue snapshots into compressed app-private storage and performs cache I/O off the main thread.
- Makes background update notifications respect the user's paused-update list.

## Imposed Store 1.3.0 production build request (versionCode 24)

Build and publish the signed Imposed Store 1.3.0 APK from the private source repository. This release adds personalised discovery, source and device-compatibility filters, SemVer-aware release selection, app quick actions and sharing, installation review, and local settings backup/import. Preserve the existing application ID and production signing identity.

Build retry for Imposed Store 1.3.0 after correcting Kotlin compile diagnostics. Build the latest private main source, retaining versionCode 24 and the existing production signing key.


## Imposed Store 1.4.0 production build request (versionCode 25)

Build and publish the signed Imposed Store 1.4.0 APK from the private source repository. This release delivers a full visual redesign of the Android storefront: vivid editorial discovery, rich featured collections, category tiles, redesigned app cards, updated app detail presentation, and stronger visual hierarchy. Preserve application ID art.imposed.store and the existing production signing identity. Do not publish private source code.


Retry Imposed Store 1.4.0 production build after correcting the Kotlin source interpolation in the private main branch. Build the latest private source at versionCode 25 and preserve the existing signing identity.


Retry production build for Imposed Store 1.4.0 (versionCode 25) using the latest private source commit. A Kotlin lightColorScheme syntax error has been corrected. Preserve the production signing identity and publish only the verified APK and manifest; keep private source code private.


Retry production build for Imposed Store 1.4.1 (versionCode 26): emergency startup-crash fix restoring the last known working storefront. Build from private main, preserve the existing production signing identity and publish only the verified APK plus latest.json. Do not publish private source code.


Rebuild Imposed Store 1.4.1 (versionCode 27) from private main. This is a corrected redesigned build, not the temporary rollback build. Replace the existing v1.4.1 APK asset using the workflow's clobber-safe release publishing path, verify the remote SHA-256, and update latest.json. Keep private source private.


## Imposed Store 1.4.2 production build request (versionCode 28)

Build and publish the signed Imposed Store 1.4.2 APK from the latest private main source. This update adapts the supplied Google Play-inspired UI plan to native Android: persistent app-detail actions, refined four-destination navigation, and real package-manager/download flows. Preserve application ID art.imposed.store and the existing production signing identity. Publish only the verified APK and latest.json; keep private source code private.


Retry Imposed Store 1.4.2 production build after fixing the discovery tab's local sort-state references. Build the latest private main source at versionCode 28, preserve the existing production signing identity, and publish only the verified APK and latest.json.


## Imposed Store 1.4.3 production build request (versionCode 29)

Build and publish the signed Imposed Store 1.4.3 APK from the latest private main source. This release implements Gemini's app-detail sheet as a native draggable modal with a dimmed backdrop, scrollable details and permanently pinned actions. Preserve application ID art.imposed.store and the existing production signing identity. Publish only the verified APK and latest.json; keep private source code private.


Retry Imposed Store 1.4.3 (versionCode 29) after adding the required Material 3 experimental API opt-in for the native draggable detail sheet. Build the latest private main source, preserve the existing production signing identity, and publish only the verified APK and latest.json.


## Imposed Store 1.4.4 production build request (versionCode 30)

Build and publish the signed Imposed Store 1.4.4 APK from the latest private main source. This release fixes installation reliability by moving APK verification and PackageInstaller work into WorkManager and making Android confirmation user actionable. Preserve application ID art.imposed.store and the existing production signing identity. Publish only the verified APK and latest.json; keep private source code private.


## Imposed Store 1.5.1 production build request (versionCode 32)

Build and publish the signed Imposed Store 1.5.1 APK from the latest private main source. This update improves search and filtered discovery, download-state refresh and unique download handling, protects installer staging files during cache cleanup, blocks invalid install targets, and releases source locks only after Android confirms a full uninstall. Preserve application ID art.imposed.store and the existing production signing identity. Publish only the verified APK and latest.json; keep private source code private.

<!-- Rebuild 1.5.1 from the latest private main after install-confirmation recovery and icon-rendering optimisations. -->

<!-- Production build trigger via merge: Imposed Store 1.5.1 versionCode 32. -->

<!-- Final 1.5.1 build trigger after production queue reset. -->

<!-- Rebuild 1.5.1 including install retry without redownloading. -->

<!-- Trigger 1.5.1 after isolating its Actions concurrency group. -->


## Imposed Store 1.5.1 production build request (versionCode 32)

Build the latest private main source now that download metadata recovery, persistent installer confirmation, signing-lineage validation, search/filter corrections and uninstall source-lock handling are complete. Preserve package art.imposed.store and the existing production signing key. Publish the verified APK and latest.json only; do not expose private source.

<!-- Final trigger: private main now includes crash-safe download metadata recovery and gzip/HTTPS catalogue transport. -->

<!-- Rebuild 1.5.1 after off-main-thread catalogue filtering and non-exported uninstall receiver hardening. -->

<!-- Build 1.5.1 now: private source includes final search responsiveness, installer recovery and source-lock security fixes. -->


Production build request: Build Imposed Store 1.5.1 (versionCode 32) from the latest private main source after fixing Android signing lineage API usage and local download refresh declaration order. Preserve application ID art.imposed.store and the existing production signing identity. Publish only the verified signed APK and latest.json; never publish private source code.


## Imposed Store 1.6.0 production build request (versionCode 33)

Build the latest private main source. This release hardens APK installation by checking the exact catalogue package/version identity, rejecting invalid SHA-256 metadata, enforcing a bounded download size, persisting release metadata across retries, surfacing failed self-update checks and partial catalogue outages, validating imported settings, and adding unit tests for artifact validation. The production workflow must run unit tests and enforce signing-certificate continuity from the first release manifest that records the certificate. Preserve package art.imposed.store and the existing signing key. Publish only the verified APK and latest.json; never expose private source code.


## Imposed Store 1.6.2 production build request (versionCode 35)

Build the latest private source. This release additionally pins Imposed Store's own APK updates to the established production signing certificate, on top of the signed F-Droid index verification and the installation, catalogue, settings, diagnostics and release-workflow hardening. Preserve package art.imposed.store and the existing signing key. Publish only the verified APK and latest.json; never expose private source code.


Retry Imposed Store 1.6.2 production build after correcting the synchronous download-metadata persistence return values. Build private main at versionCode 35, run the release unit tests, preserve the pinned production signing certificate, and publish only the verified APK and latest.json.


## Imposed Store 1.7.0 production build request (versionCode 36)

Build the latest private main source. This release separates the storefront Compose screens from activity/navigation state, corrects the Games destination so it only displays game listings and game categories (with a truthful empty state), and preserves the 1.6.x APK verification, F-Droid signed-index verification, durable download metadata, first-party signer pin and signing-key continuity gates. Preserve package art.imposed.store and the existing signing key. Publish only the verified APK and latest.json; never expose private source code.

## Imposed Store 1.7.1 production build request (versionCode 37)

Build the latest private main source. This release repairs F-Droid catalogue loading by verifying the signed index with Android-compatible JarFile verification, and fixes the Imposed Store self-update action by allowing only its own package through the source-lock exception while retaining the pinned production signer and Android's installed-signature compatibility checks. Preserve package art.imposed.store and the existing production signing key. Run all release unit tests and publish only the verified signed APK and latest.json; never expose private source code.


## Imposed Store 2.0.0 production build request (versionCode 38)

Build the latest private main source. This major release introduces Imposed Studio with on-device APK inspection (package identity, version, SDK requirements, requested permissions, SHA-256 and signer digest), device intelligence, local download-file browsing and repository connectivity diagnostics. It also introduces the premium dark visual system and makes dark mode the first-run default. Preserve package art.imposed.store and the existing production signing key/certificate. Run release unit tests, verify signing continuity and publish only the verified signed APK and latest.json. Keep all private source code out of this public release repository.


Retry Imposed Store 2.0.0 production build after fixing the Studio navigation Kotlin syntax error caught by release unit tests. Build private main versionCode 38, run release unit tests, preserve the existing production signing key and certificate, and publish only the verified APK and latest.json.


## Imposed Store 2.1.0 production build request (versionCode 39)

Build and publish the latest private main source. This release retires permanent single-source locking and replaces it with exact package identity, Android signing-certificate and valid signing-lineage checks, published SHA-256 verification, and strict version-upgrade protection. It also adds bounded APK inspection, a searchable installed-app library, functional local file management, stronger HTTPS repository checks, and removes automatically generated Featured/Recommended sections that were not genuinely curated. Preserve package art.imposed.store and the existing production signing key/certificate. Run release unit tests, verify signing continuity, and publish only the verified signed APK and latest.json. Never expose private source code.


## Imposed Store 2.1.1 production build request (versionCode 40)

Build and publish the latest private main source. This follow-up includes the source-independent background update notification fix and prevents APK files in File Studio from launching Android's installer outside Imposed Store's inspection and verification path. It carries forward the 2.1.0 package identity, certificate-lineage, strict version and SHA-256 checks, bounded APK inspection, installed-app library, file management and truthful catalogue sections. Preserve package art.imposed.store and the existing production signing key/certificate. Run release unit tests, verify signing continuity, and publish only the verified signed APK and latest.json. Never expose private source code.


## Imposed Store 2.2.0 production build request (versionCode 41)

Build and publish the latest private main source. This is the full native UI rebuild based on the supplied Imposed Store mobile frontend: Liquid Glass styling, three-tab Discover / Games / Library navigation, live catalogue hero, persistent search, updates badge in the header, and Settings / Studio / refresh in the menu. Preserve the native Android DownloadManager, verification worker, certificate and signing-lineage checks, package/version checks, SHA-256 validation, app details, screenshots, favourites, updates, library, downloads and Studio functionality. The legacy single-source lock preferences are cleared and source is retained only as installation provenance. Preserve package art.imposed.store and the existing production signing key/certificate. Run release unit tests, build and verify the signed APK, and publish only the APK and latest.json. Never expose private source code.


## Imposed Store 2.3.0 production build request (versionCode 42)

Build the latest private main source. This release corrects the catalogue publisher model: Imposed Entertainment is the single first-party source brand, while Imposed Store, Imposed Entertainment (the app) and ApexPulse are app listings. F-Droid remains a separate provider. It also migrates old cached/download provenance labels, consolidates first-party catalogue refresh under one provider with partial-manifest failure handling, extracts catalogue filtering and repository orchestration into testable components, replaces arbitrary first-ten recommendations with a locally version-controlled editorial manifest, and clarifies first-install publisher trust and checksum limitations. Preserve package art.imposed.store and the existing production signing key/certificate. Run release unit tests, verify signing continuity, and publish only the verified signed APK and latest.json. Never expose private source code.


## Imposed Store 2.3.1 production build request (versionCode 43)

Build the latest private main source. This follow-up expands Imposed Studio Network Lab to four concurrent HTTPS checks covering the Imposed Entertainment, Imposed Store, ApexPulse and F-Droid catalogue endpoints. Diagnostic redirects are restricted to credential-free HTTPS. It also normalises legacy first-party GitHub repository provenance to the Imposed Entertainment brand. Preserve package art.imposed.store and the existing production signing key/certificate. Run release unit tests, verify signing continuity, and publish only the verified signed APK and latest.json. Never expose private source code.
