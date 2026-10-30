# Building

## Requirements

- JDK **17–23** (Android Studio's embedded JBR works; newer Homebrew JDKs break this Gradle version)
- NDK **27.2.12479018**, build-tools **36.0.0**, compileSdk **36**
- Plenty of free disk for the Gradle cache; after big builds stop the Gradle daemon and the Kotlin compile daemon (`./gradlew --stop`) — together they can hold ~5 GB

## Scripts

```bash
# PRIORITY — direct (standalone) ARM release, ~55–60 MB
scripts/release-apk.sh --arm

# Direct, all ABIs
scripts/release-apk.sh --fat

# Bazaar flavor (Cafe Bazaar payments) — only when a Bazaar build is needed
scripts/release-apk-bazaar.sh --arm
scripts/release-apk-bazaar.sh

# Re-sign + verify without rebuilding
scripts/release-apk.sh --skip-build
```

Outputs land in `dist/TheCat-<version>[-ARM][-Bazaar]-ZeroHub.apk`. Each script builds, **re-signs with `apksigner`** (Gradle's own signing output is not trusted here), verifies v1/v2/v3, and copies to `dist/`.

## Flavors

| Flavor | Module | Payment layer |
|--------|--------|---------------|
| Standalone | `TMessagesProj_AppStandalone` | invoice / WebView path (the priority build) |
| Bazaar | `TMessagesProj_AppBazaar` | Poolakey / Cafe Bazaar |

All flavors share `applicationId com.thecat.messenger` and the release keystore, so installing over an existing copy replaces it in place.

## Signing material

- **Locally:** credentials live in `~/.gradle/gradle.properties` (`RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`, `RELEASE_STORE_PASSWORD`) and the keystore file itself is git-ignored. Never commit them.
- **In CI:** the same values exist only as GitHub Actions secrets: `KEYSTORE_B64` (base64 of the keystore), `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`, `RELEASE_STORE_PASSWORD`. These are the only confidential values in the whole project.

## Continuous integration

Workflows live in this repository:

- **Release** (`release.yml`) — manual run or a `v*` tag: builds the direct ARM APK, direct all-ABIs APK, and direct + Bazaar AABs; signs them; verifies the catnet artifacts in each output; publishes a GitHub Release.
- **Version bump** (`version-bump.yml`) — on every push to `main`, bumps `APP_VERSION_CODE` in a dedicated bot commit (`chore: bump versionCode to N [skip ci]`), because stores reject a reused versionCode.

Native builds need the repository's submodules (`actions/checkout` with `submodules: recursive` — already configured).

## Store billing note (R8)

If you touch the billing chain, keep the keep-rules in the **library's** `TMessagesProj/proguard-rules.pro` (the library's own R8 pass cannot see app-module subclasses and has twice folded the bridge to null without them). Verify on the built APK: `apkanalyzer dex code --class org.telegram.messenger.billing.StoreBilling <apk>` — `get()` must end in `invoke-virtual … getStoreBillingBridge`.
