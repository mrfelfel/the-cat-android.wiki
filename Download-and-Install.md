# Download and Install

All builds are published on the [Releases page](https://github.com/mrfelfel/the-cat-android/releases) of this repository.

## Which file do I need?

| Artifact | Use it when |
|----------|-------------|
| `TheCat-<ver>-ARM-ZeroHub.apk` | **Default for phones.** ARM-only, smallest APK, covers virtually every real device. |
| `TheCat-<ver>-ZeroHub.apk` | All ABIs (arm + x86/x86_64) — emulators and rare x86 devices. |
| `TheCat-<ver>-ZeroHub.aab` | Upload bundle for Google Play–style stores (not for direct install). |
| `TheCat-<ver>-Bazaar-ZeroHub.aab` / `.apk` | The **Cafe Bazaar** build — pays Premium/Stars through the Bazaar wallet instead of the invoice/WebView path. |

## Installing

1. Download the APK from the release page.
2. Open it and allow installation from unknown sources when prompted.
3. Installing over an existing copy replaces it in place — all flavors share the application id `com.thecat.messenger`.

**Version rule:** `versionCode` only ever goes up (the release bot bumps it on every publish). Android refuses to install a *lower* `versionCode` over an existing install, so always take the newest release when upgrading.

## If Google Play Protect warns you

The Cat is not distributed through Google Play, and Play Protect's on-device model frequently flags independent Telegram-family clients as a false positive. Facts to check for yourself:

- VirusTotal reports of the published releases come back **0 detections across dozens of engines** (including Google's).
- The full source is in this repository — there is no hidden downloader, no dynamic code loading, and no added permissions versus stock Telegram.
- The only things deliberately never committed are the app-signing credentials (they exist only in the repository's Actions secrets).

To continue with the install: Play Protect dialog → **More details → Install anyway**.

## Signature

Release APKs are signed with the project's release key (ZeroHub certificate). All official builds of a given line share one signature, so in-place upgrades keep working. If a downloaded APK does not install with a signature error, you downloaded it from somewhere else.
