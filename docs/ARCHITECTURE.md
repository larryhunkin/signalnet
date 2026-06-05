# Signal Net 2.0 — Architecture

**Version:** 0.1 (draft, pre-implementation)
**Audience:** contributors. Read [THREATMODEL.md](THREATMODEL.md) and [REUSE-VS-BUILD.md](REUSE-VS-BUILD.md) first.

---

## 1. The shape of the system

Five layers, bottom to top. Each layer knows only about the one directly below it through a narrow interface. The two bottom layers are **reused**, not invented; the value we add is layers 3–5.

```
┌─────────────────────────────────────────────┐
│ 5. App / UX        compose, contacts, status │
├─────────────────────────────────────────────┤
│ 4. Gateway/Uplink  "I have internet → flush" │
├─────────────────────────────────────────────┤
│ 3. Store & Forward queue, dedupe, TTL, hops  │  ← the heart, ours
├─────────────────────────────────────────────┤
│ 2. Transport       BLE / Wi-Fi Aware / LoRa  │  ← pluggable adapters
├─────────────────────────────────────────────┤
│ 1. Identity+Crypto keys, E2E sealed bundles  │  ← reuse libraries
└─────────────────────────────────────────────┘
```

The engine never knows which radio it is using. That is the single most important architectural property in this document — it is what lets phones, LoRa, fixed relays, and data mules all carry the same message with the same code.

---

## 2. Layer 1 — Identity & crypto

- Each user is a **Curve25519 keypair**. The public key *is* the identity. There is no central registry and no usernames that need a server.
- **Add a contact** by scanning a QR fingerprint out-of-band — the in-person key exchange models Bramble's BQP (QR Code Protocol). This is what prevents a man-in-the-middle from substituting keys.
- **Messages are sealed bundles**, encrypted to the recipient's public key (`crypto_box` sealed-box semantics via libsodium / PyNaCl), so every relay carries opaque ciphertext it cannot read. Sender authenticity is a **separate inner signature** inside the sealed payload.
- We adopt Bramble / Noise / libsodium **wholesale**. We do not implement primitives. See [REUSE-VS-BUILD.md](REUSE-VS-BUILD.md).

**Crypto envelope (conceptual):**

```
sealed_bundle = seal_to(recipient_pubkey,
                        sign(sender_privkey, plaintext_message))
```

A relay sees only `sealed_bundle` + the minimal routing header it needs (see [WIRE-FORMAT.md](WIRE-FORMAT.md)).

---

## 3. Layer 2 — Transport abstraction (the key interface)

Every radio implements **one** internal contract. This seam is the whole reason the network behaves identically in a crowded rest stop and on an empty highway.

```python
# core/transport/base.py  (planned — spec only, not yet implemented)
from abc import ABC, abstractmethod
from dataclasses import dataclass
from typing import Callable, Iterable


@dataclass(frozen=True)
class PeerHandle:
    """An opaque reference to something currently in range.
    The engine never inspects this; only the transport that issued it does."""
    transport_id: str
    address: bytes          # transport-local; e.g. a BLE rotating address


@dataclass(frozen=True)
class Capabilities:
    max_payload: int        # bytes deliverable in one send() without app-level chunking
    supports_background: bool
    has_internet: bool      # True only for a gateway-capable transport right now
    typical_range_m: int    # advisory, for diagnostics/UX


class Transport(ABC):
    """One contract, many radios: BleTransport, WifiAwareTransport,
    LoRaTransport, TorTransport, and FakeTransport (the simulator)."""

    @abstractmethod
    def discover_peers(self) -> Iterable[PeerHandle]:
        """Who is in range right now."""

    @abstractmethod
    def send(self, peer: PeerHandle, bundle_bytes: bytes) -> None:
        """Hand an opaque blob to one peer. May fail silently if the peer
        left range; the store-and-forward layer is responsible for retry."""

    @abstractmethod
    def on_receive(self, callback: Callable[[bytes], None]) -> None:
        """Register a sink for inbound opaque blobs."""

    @abstractmethod
    def capabilities(self) -> Capabilities:
        ...
```

Adapters are written **one at a time**, and the simulator's `FakeTransport` is written first so the engine above can be fully tested before any real radio exists:

| Adapter | Tier | Notes |
|---------|------|-------|
| `FakeTransport` | — | In-memory; drives the M1 simulator. Built first. |
| `BleTransport` | 1 | BLE advertising + GATT. See §3.1. |
| `LoRaTransport` | 2/3 | Talks to a Meshtastic-class node over BLE serial. |
| `WifiAwareTransport` | 1 | Android NAN; higher bandwidth in dense clusters. Later. |
| `TorTransport` | 5 | Reaches the rendezvous inbox when internet exists. |

### 3.1 The phone transport: BLE advertising + GATT

- Each phone advertises under the **Signal Net service UUID** with a tiny header (message ID, chunk index, chunk count) under a **rotating private address** — recognizable to contacts, not trackable by bystanders.
- Nearby phones **scan with a UUID filter**, so the radio only wakes for Signal Net traffic (battery).
- Legacy BLE advertising carries **31 bytes** total (~20–27 usable after headers); Bluetooth 5 **extended advertising** raises a single broadcast to **255 bytes** (and ~1650 chained). Anything larger than fits in an advertisement triggers a **brief automatic GATT connection** — no user prompt, no internet — to transfer the full sealed bundle, then disconnect.
- The receiver stores, **dedupes by hash**, and re-advertises onward. Epidemic flood, hop by hop.

**The iOS limit (design around it, do not fight it):** a backgrounded iPhone advertises poorly — it drops its name, hides the service UUID in an "overflow area" only other iOS devices read, and cannot carry arbitrary manufacturer data. So an iPhone is a strong node *with the app open or charging* and a weak one asleep in a pocket. Android relays in the background via a foreground service. **Mitigation:** lean on always-on **anchor nodes** — and an anchor can simply be an old Android phone on a charger running the app. Still 100% over-the-counter.

**Why not Wi-Fi SSID stuffing?** Ruled out for phones: emitting rotating SSIDs and sniffing nearby names both require monitor mode (rooting or external hardware). Android throttles Wi-Fi scans to ~4 per 2 minutes; iOS exposes no nearby-SSID list at all. BLE advertising is the OS-sanctioned way to broadcast small arbitrary bytes for any nearby device to read without connecting. (SSID/beacon stuffing survives only as an experimental plug on capable tier-3 nodes that can run monitor mode — never on the phone path.)

---

## 4. Layer 3 — Store & forward (the heart)

This is the part that is genuinely ours and gets the most engineering care. It is also the part proven **entirely in simulation** before any radio exists (Milestone 1).

Each node keeps an **outbox** of bundles. Per bundle it tracks:

- `bundle_hash` — content address / dedupe key
- `recipient_pubkey` — who it's for
- `ttl` / `expiry` — when to drop it
- `hop_count` / `hop_limit` — bounds flooding
- `seen_by` — a **bloom filter** of nodes known to already hold it

**On every contact** (two nodes come into range):

1. Exchange compact **digests** ("what do you have / what do I need").
2. **Push** what the peer lacks; **pull** what you lack.
3. **Dedupe by hash**; never store the same bundle twice.
4. **Drop** anything past its TTL.
5. Carry **delivery receipts** back as their own tiny bundles.
6. **Reassemble** chunks by `msgID` and verify the whole by hash.

**Routing = epidemic flooding with TTL + hop limits.** The simplest thing that works. Smarter routing (Spray-and-Wait, which caps the number of copies to bound overhead while keeping most of epidemic's delivery rate) is a **later optimization, explicitly not a v0 concern.**

```
Contact(A, B):
    digest_A = A.summarize_outbox()      # bundle hashes A holds
    digest_B = B.summarize_outbox()
    for h in digest_A - digest_B:        # B lacks these
        if not B.bloom.probably_has(h):
            B.receive(A.get(h))
    for h in digest_B - digest_A:         # A lacks these
        if not A.bloom.probably_has(h):
            A.receive(B.get(h))
    A.drop_expired(); B.drop_expired()
```

### 4.1 Messages and chunking

A message — a short text or a Codec 2 voice clip (intelligible speech at 700–3200 bit/s, so ~10 s is ~1 KB) — is fragmented into many small numbered chunks, each small enough to ride one BLE advertisement or one LoRa frame:

```
chunk = [ msgID | chunkIndex | chunkCount | payloadBytes ]   (inside a sealed bundle)
```

The destination collects chunks **in any order, across any mix of transports and hops**, reassembles by `msgID`, and verifies by hash. A voice clip can therefore trickle across the country one fragment at a time — some chunks over BLE in a town, some over LoRa on the highway, some ferried by a truck — and still arrive whole. Full byte layout: [WIRE-FORMAT.md](WIRE-FORMAT.md).

---

## 5. Layer 4 — Gateway / uplink sharing

Any node that detects **real internet** (cell, Wi-Fi, or Starlink) becomes an on-ramp for everyone in its local mesh:

- It **flushes** deliverable bundles to a **Tor rendezvous inbox** — a dumb, encrypted store-and-forward keyed by recipient pubkey that never sees plaintext.
- It **injects** any inbound bundles destined for people reachable in its local mesh.

Up north this is literal: a cabin or a Starlink-equipped truck becomes a whole region's on-ramp, and a message from someone who never touched it still gets out because it hopped there first.

---

## 6. Layer 5 — App / UX

- Compose **text** and **short compressed voice**.
- **Honest status model:** `Queued → In transit (n hops) → Delivered` — never a fake "sent." See [THREATMODEL.md](THREATMODEL.md) §7. Patient delivery only feels acceptable if the interface is honest that it's patient.
- Contacts via QR fingerprint scan; identity is the public key.

The app is out of scope for this Python core repo; the core is a portable library the app will eventually bind to.

---

## 7. The five-tier range model (how layers map to hardware)

| Tier | Hardware | Transport adapter | Range/hop |
|------|----------|-------------------|-----------|
| 1 | Stock phone | `BleTransport`, `WifiAwareTransport` | ~10–100 m |
| 2 | Phone + ~$25 LoRa node (BLE-paired) | `LoRaTransport` | ~2–15 km |
| 3 | Fixed solar LoRa relay | `LoRaTransport` (headless core) | ~2–15 km, 24/7 |
| 4 | A moving vehicle | any of the above, in motion | unlimited |
| 5 | Any node with internet | `TorTransport` | global |

Same `Transport` contract at every tier. The engine cannot tell them apart, and does not need to.

---

## 8. Planned package layout (Python core)

> Documented here as the target. **No code exists yet** — this repo is at Milestone 0 (spec only).

```
signalnet/
├── core/
│   ├── identity/        # keypairs, QR contact-add, fingerprints (wraps PyNaCl)
│   ├── crypto/          # sealing/unsealing, signing — thin wrapper, no primitives
│   ├── bundle/          # Bundle + chunk encode/decode (see WIRE-FORMAT.md)
│   ├── store/           # outbox, dedupe, TTL, bloom filter, delivery receipts
│   ├── routing/         # epidemic flooding now; spray-and-wait later
│   ├── engine.py        # the contact loop: digest → push/pull → dedupe → reassemble
│   └── transport/
│       ├── base.py      # the Transport ABC (see §3)
│       └── fake.py      # FakeTransport for the simulator
├── sim/                 # M1: N moving nodes, intermittent contact, metrics
├── docs/
└── tests/
```

The same `core/` is intended to run unchanged on a phone (via binding), a desktop, and a headless Raspberry Pi relay — **one engine, many transports.**

---

## 9. What's settled vs. open

**Settled:** the layer split; the `Transport` seam; sealed bundles + inner signature; epidemic-flood-first routing; chunked messages; honest status UX; simulate-before-radio.

**Open (tracked in [ROADMAP.md](../ROADMAP.md) and [THREATMODEL.md](THREATMODEL.md) §8):** spam/sybil resistance, end-to-end forward secrecy under long delays, rendezvous-inbox metadata leakage, the exact digest/anti-entropy wire format (will study Bramble's BSP before finalizing).
