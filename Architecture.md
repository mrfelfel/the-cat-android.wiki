# Architecture

## Lineage

The Cat is built from **official Telegram for Android `12.10.1`** (upstream base commit `62b56a07c`, verified present in [DrKLO/Telegram](https://github.com/DrKLO/Telegram)). The public history of this repository is a rebuilt **patch series**: the official commit, followed by The Cat's own commits (build setup, rebrand, fonts/Persian, single server + catnet, Bazaar billing, docs, CI). Nothing from before the rebrand exists in it.

## Single-server model

Unlike stock Telegram's multi-DC network, the client is pinned to **one self-hosted Cat server**:

- `TheCatServers` maps DC 1–5 onto a single `host:port` and locks the server RSA key for every account.
- At startup each activated account has its server config restored (`applyStoredServerToAccount`) without resetting auth keys.
- The official Telegram network is not offered; a legacy account still bound to it is logged out.

## catnet — address discovery

The hard-coded seed address is only the fallback. On every launch the app starts **catnet** resolution (from `the-cat-network-base`):

1. Result is read from the local cache (`catnet-servers.json`) before any network work on subsequent launches.
2. If resolution runs, layers are tried in order: seed probe → static mirror IPs → encrypted DNS (DoT/DoH) → plain UDP DNS → DNS TXT → a relay script.
3. The published `servers.json` is AES-256-GCM encrypted and Ed25519 signed, so a hijacked mirror or a manipulated network path can never feed the client bad addresses.
4. When a *new* reachable address is found, accounts are re-pointed once; discovery never loops and never breaks connectivity — on failure the seed simply stays.

## Transport

Client connections use Telegram's obfuscated2 transport (**EF framing** today): a 64-byte random intro carrying a fixed `ef ef ef ef` selector, then an AES-CTR stream keyed from the intro itself. Everything after those 64 bytes is an encrypted stream; the fixed selector is simply a **recognizable pattern on the wire**, which is what the [Server](Server) page and the [server transport specification](https://github.com/mrfelfel/the-cat-android/blob/main/docs/SERVER_MASKING_SPEC.md) address — changing that pattern while keeping old clients fully compatible.

## Build flavors

| Flavor | Module | Payment path |
|--------|--------|--------------|
| Standalone (priority) | `TMessagesProj_AppStandalone` | Google invoice / WebView fallback |
| Bazaar | `TMessagesProj_AppBazaar` | Cafe Bazaar (Poolakey) in-app billing |

All flavors share `applicationId com.thecat.messenger` and the release keystore.

## Native stack

- `tgnet` — the MTProto stack (connections, handshake, datacenter) plus `TgNetWrapper`.
- `libtmessages.49.so` — media, voip and everything else upstream builds natively.
- `liblanguage_id_l2c_jni.so` — Google ML Kit language identification (official Maven dependency, used by translation).
- `catnet.aar` — the Go-based address discovery library (gomobile).
