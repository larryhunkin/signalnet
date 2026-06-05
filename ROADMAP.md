# Signal Net 2.0 — Roadmap

Each milestone is **a thing that works and is demoable.** Do not start the next until the current one runs. This is the discipline that keeps an ambitious project from collapsing under its own scope.

Legend: ☐ todo · ◐ in progress · ☑ done

---

## M0 — Spec & skeleton (the cheap, decisive week) — ◐ IN PROGRESS

The current state of this repo.

- ☑ Write [THREATMODEL.md](docs/THREATMODEL.md) (what it is / is not, adversaries, honest limits).
- ☑ Write [ARCHITECTURE.md](docs/ARCHITECTURE.md) (5 layers, Transport interface, package layout).
- ☑ Write [WIRE-FORMAT.md](docs/WIRE-FORMAT.md) (Bundle + chunk fields and sizes — draft).
- ☑ Write [REUSE-VS-BUILD.md](docs/REUSE-VS-BUILD.md) (one-page reuse vs. build).
- ☑ Write [CANADA-DEPLOYMENT.md](docs/CANADA-DEPLOYMENT.md) (spectrum law, cold, highways).
- ☑ Repo hygiene: README, LICENSE (GPL-3.0), SECURITY.md, CONTRIBUTING.md, .gitignore.
- ☐ Read Bramble's BTP/BSP specs end-to-end; capture notes that update WIRE-FORMAT §5.
- ☐ Set up the Python core package skeleton + CI that builds (deferred — current scope is docs only).

**Done when:** a newcomer can read the repo and understand exactly what we're building, what we're reusing, and what we refuse to claim.

---

## M1 — Store-and-forward in simulation (no radios yet) — ☐

The de-risking milestone. Proves the heart of the system in pure software, for almost no cost, before any hardware.

- ☐ Implement the engine: outbox, digests, dedupe, TTL, epidemic forwarding, delivery receipts, chunk reassembly.
- ☐ Build `FakeTransport` + a simulator of N moving nodes with random, intermittent contact.
- ☐ Prove a message routes A→Z across nodes that never meet directly.
- ☐ Prove dedupe + hop limits bound traffic (the queue doesn't explode).
- ☐ Prove a chunked voice-sized payload reassembles correctly across mixed, out-of-order delivery.

**Done when:** the simulator delivers across multi-hop, mobile, sparse (highway-like) topologies and the queue stays bounded. **De-risks the whole project.**

---

## M2 — Crypto layer — ☐

- ☐ Identity keys (Curve25519 via PyNaCl).
- ☐ QR contact-add (fingerprint scan), modeled on Bramble BQP.
- ☐ Sealed bundles (`crypto_box` sealed boxes) + inner sender signature (Ed25519).
- ☐ Wire crypto into the bundle format; relays handle only ciphertext + routing header.
- ☐ Update THREATMODEL to reflect what's actually implemented (esp. forward-secrecy status).

**Done when:** simulated nodes exchange end-to-end sealed messages that relays provably cannot read, with verifiable sender authenticity.

---

## M3 — First real transport: BLE (phones) — ☐

- ☐ `BleTransport`: advertise under the service UUID with rotating private address; scan with UUID filter.
- ☐ Automatic GATT fallback for payloads larger than an advertisement.
- ☐ Android background relay via foreground service; document the iOS background limitation and the anchor-node mitigation.
- ☐ Two physical devices exchange a real message with no internet.

**Done when:** two phones (or a phone + an old Android anchor on a charger) deliver a message device-to-device, offline.

---

## M4 — LoRa tier + fixed relay — ☐

- ☐ `LoRaTransport` talking to a Meshtastic-class node over BLE serial.
- ☐ Headless core build on a Raspberry Pi as a fixed relay.
- ☐ Demonstrate a multi-kilometer hop and a relay bridging two clusters that can't see each other.

**Done when:** a message crosses a gap no phone-to-phone link could, via LoRa.

---

## M5 — Internet gateway + Tor rendezvous — ☐

- ☐ Minimal encrypted blob inbox as a Tor hidden service (dumb on purpose; never sees plaintext).
- ☐ `TorTransport`: any node with internet flushes deliverable bundles and injects inbound ones.
- ☐ End-to-end: a message originates off-grid, hops to a gateway, and is delivered to a recipient elsewhere.

**Done when:** an off-grid sender reaches an internet recipient through an opportunistic chain ending at any gateway node.

---

## M6 — App / UX + field pilot — ☐

- ☐ Compose text + short Codec 2 voice; contacts via QR.
- ☐ Honest status UI: `Queued → In transit (n hops) → Delivered`.
- ☐ Small real-world pilot on a Canadian highway / remote-area route.
- ☐ Write up measured delivery times honestly (including the hours-to-days cases).

**Done when:** real people send real messages over a real multi-tier deployment, and we can state measured performance without exaggeration.

---

## Later optimizations (explicitly not now)

- Spray-and-Wait or other copy-bounded routing (replaces naïve epidemic flooding).
- Spam/sybil resistance (rate-limiting, proof-of-work, web-of-trust gating).
- End-to-end forward secrecy under long delays.
- Wi-Fi Aware transport for higher bandwidth in dense clusters.
- A Rust rewrite of the core for on-device performance, if/when the Python core's design is proven.
