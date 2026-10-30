# The Cat

**A strong, stable messenger.** The Cat is an independent build of the Telegram for Android client (12.10.1 base), pinned to a single self-hosted Cat server, with Persian-first typography (Vazir), the Jalali calendar, and Toman-denominated prices.

The mission is a dependable connection: the client must stay reachable when ordinary network paths become unreliable — DNS lookups fail, routes drop, or links degrade — which is what the built-in **catnet** address discovery is for.

## Start here

| Page | What it covers |
|------|----------------|
| [Download and Install](Download-and-Install) | Getting the APK, choosing a build, Play Protect notes |
| [Architecture](Architecture) | How the fork, the single-server model, and catnet fit together |
| [Server](Server) | TESSMTPROTO, traffic patterns, and operations checklist |
| [Building](Building) | Local builds, flavors, signing, and CI releases |
| [Development](Development) | Repo model, publishing flow, and conventions |

## Quick facts

- **One public repository:** [mrfelfel/the-cat-android](https://github.com/mrfelfel/the-cat-android) — a real GitHub fork of [DrKLO/Telegram](https://github.com/DrKLO/Telegram) carrying The Cat as a clean patch series on top of upstream `12.10.1`.
- **Releases:** [github.com/mrfelfel/the-cat-android/releases](https://github.com/mrfelfel/the-cat-android/releases)
- **Deep documentation:** the [`docs/`](https://github.com/mrfelfel/the-cat-android/tree/main/docs) folder in the repository (English) — including the full [server transport specification](https://github.com/mrfelfel/the-cat-android/blob/main/docs/SERVER_MASKING_SPEC.md).
- **License:** GPL v2+ (same as upstream Telegram).
