# Server

The Cat's backend is **TESSMTPROTO** — a proprietary, self-built protocol based precisely on MTProto. The client speaks it through the standard obfuscated transport, so everything below the 64-byte intro (auth keys, ping, `getDifference`) is ordinary MTProto behavior.

> Full specification: [`docs/SERVER_MASKING_SPEC.md`](https://github.com/mrfelfel/the-cat-android/blob/main/docs/SERVER_MASKING_SPEC.md) — written for the server side, backward compatible.

## Traffic patterns (why connections drop and re-open)

The client's intro carries a **fixed `ef ef ef ef` selector** at bytes 56–59. Any network device that pattern-matches this signature resets the connection; the client then retries the unfinished handshake **every second**, which is exactly what users perceive as "constant disconnects, new connections opening all the time".

The core server patch (the base of every scheme): treat **any selector** as EF framing instead of only `ef`. Old clients keep sending `ef` and are processed byte-for-byte identically; new clients can randomize those bytes. Security is unaffected — the AES key derives from the whole intro, not the selector.

| Scheme | Idea | Cost |
|--------|------|------|
| A | Random selector (removes the fixed pattern from the wire) | ~3 lines client + core patch |
| B | EF-v2: length masked with a byte derived from the intro + random padding | small, both ends |
| C | Choose framing from inside the intro (`f(intro)`) — no fixed marker at all | small |
| D | TLS-shaped framing (client hello already exists in `ConnectionSocket.cpp`) or a proxy front with port 443 + real certificate | record layer must be added to TESSMTPROTO |
| E | Multiple ports + catnet-published mirrors | complements A–D for port-level issues only |

Deployment order: **server first** (core patch + flag + log counters), client second. Success = the `ef` counter never drops after deploy, and the 1-second retry storm collapses after the client stage.

## Operations checklist

- **Idle timeout ≥ 600 s** — the client pings roughly every 180 s; a shorter server timeout causes periodic disconnects.
- **Answer pings promptly** — ignored pings produce ~20–40 s disconnect cycles.
- **Process stability** — every restart forces every client to reconnect and run `getDifference`.
- In logs, look for: accept without completed init, repeated DH handshakes from a single IP (that is the client's 1-second storm showing up), and process restarts.

## Disconnect timing fingerprints

| Interval | Likely cause |
|----------|--------------|
| ~1 second | handshake never completes (server closes mid-way, or the path resets it) |
| ~20–40 s | connects, then pings get no answer |
| ~3 minutes | server idle timeout shorter than the client ping |
| irregular, some networks only | path issue — confirm from an alternative network/ISP |

## Related server work

- Billing (`payments.assignBazaarTransaction`, receipts, anti-replay): [`docs/BAZAAR_SERVER_TODO.md`](https://github.com/mrfelfel/the-cat-android/blob/main/docs/BAZAAR_SERVER_TODO.md)
- Rebrand rules for langpacks, service messages and pushes: [`docs/REBRAND_BACKEND_REPORT.md`](https://github.com/mrfelfel/the-cat-android/blob/main/docs/REBRAND_BACKEND_REPORT.md)
