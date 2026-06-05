# Signal Net 2.0 — Threat Model

**Version:** 0.1 (draft, pre-implementation)
**Status:** This is a *design-stage* threat model written before any code. It is a contract with ourselves about what we will and will not claim. It is a living document; every security-relevant design decision should be checked against it.

> ⚠️ **The implementation is unaudited and incomplete. Nothing here is a promise of safety. Do not rely on Signal Net for life-safety, for evading a capable state adversary, or for any situation where a failed or intercepted message causes serious harm.**

---

## 1. Why write this first

The history of secure messaging is a graveyard of apps that shipped confident security claims on top of unreviewed crypto and unexamined assumptions — Bridgefy's early broken encryption is the canonical example. The single cheapest way to avoid joining them is to state, in plain language and *before* building, exactly what the system defends against and what it does not. Scope creep and over-claiming are the same failure; this document is the guard against both.

## 2. What Signal Net is good for

- **Off-grid, disaster, and remote-area messaging** where conventional infrastructure (cell, internet) is absent, destroyed, or congested.
- **Low-bandwidth text** and **tiny compressed voice** (Codec 2, ~700–3200 bit/s — a 10-second clip is roughly a kilobyte).
- **Eventual delivery** when no continuous path exists between sender and recipient — the message diffuses across opportunistic contacts over minutes, hours, or occasionally days.
- **Confidentiality of message *content*** end-to-end: relays carry sealed bundles they cannot read.
- **Metadata resistance** against local and passive network observers, via sealed bundles and an internet uplink that exits through a Tor rendezvous rather than a fixed server that sees who talks to whom.

## 3. What Signal Net is explicitly NOT

State these out loud, in the UI and the docs, every time:

- **Not real-time.** Latency is minutes to days. It is a courier, not a phone call.
- **Not high-bandwidth.** No images, no files, no video in v1. Tiny text and tiny voice only.
- **Not anonymous from your own contacts.** People you exchange keys with know they are talking to you. That is the point of authenticated messaging.
- **Not proof against a global passive adversary** who can observe radio emissions across a wide area and correlate timing/location. Opportunistic radio relaying is inherently observable at the physical layer.
- **Not guaranteed delivery.** Best-effort. A message can expire (TTL), or simply never find a path. The UX must never imply otherwise.
- **Not a replacement for Signal/WhatsApp** where you have internet. It is for when you don't.

## 4. Assets we protect

| Asset | Protection goal |
|-------|-----------------|
| Message **content** | Confidentiality + integrity, end-to-end. A relay never sees plaintext. |
| Sender **authenticity** | A recipient can verify which contact actually sent a message (inner signature). |
| Recipient **identity at rest** | A captured relay's outbox should not trivially reveal *who* a bundle is for beyond what routing requires. |
| The user's **long-term identity key** | Must never leave the device unencrypted; compromise is catastrophic and unrecoverable for past forward-secret sessions only if FS is in place. |
| **Network liveness** | The store-and-forward queue must not be trivially floodable into uselessness (DoS). |

## 5. Adversaries we consider

**A1 — Passive local eavesdropper (in scope).** Someone within radio range running a sniffer. Sees that *a* Signal Net device is present and that traffic is flowing. **Must not** learn message content or reliably link a rotating address to a long-term identity (BLE uses rotating private addresses; bundles are sealed).

**A2 — Malicious relay / hostile node (in scope).** A node that runs our software (or a clone) and participates in forwarding. It carries opaque sealed bundles. **Must not** read content, forge sender authenticity, or silently corrupt messages (integrity-checked by hash + inner signature). It *can* drop bundles or refuse to forward — we tolerate this through redundancy (epidemic flooding), not prevent it.

**A3 — Network flooder / spammer (in scope, partially).** Injects garbage bundles to exhaust queues and battery. Mitigated by TTL, hop limits, per-bundle size caps, dedupe-by-hash, and bloom-filtered "who already has this." Not fully solved; rate-limiting and proof-of-work are open questions tracked in the roadmap.

**A4 — Device thief / coercion (partially in scope).** Physical access to an unlocked device exposes that user's messages and contacts. Mitigated by at-rest encryption of the identity key and local store, but **not** by plausible deniability or duress features in v1. Documented as a limit.

**A5 — Global passive adversary / state-level radio surveillance (OUT of scope).** An actor who can monitor RF emissions across a region and correlate timing, location, and movement. We do **not** defend against this and must say so. Tor at the uplink helps against network-layer correlation but nothing at the radio layer hides that a device is emitting.

**A6 — Supply-chain / malicious app build (out of scope for the protocol, in scope for process).** Addressed by reproducible builds, signed releases, and open source — process controls, not protocol features.

## 6. Security properties we rely on (and reuse)

- **End-to-end sealing:** every bundle is encrypted to the recipient's public key so intermediaries carry ciphertext only. Built on a reviewed library (libsodium / `crypto_box` sealed boxes), **never hand-rolled primitives.**
- **Authenticated identity:** each user is a Curve25519 keypair; the public key *is* the identity; contacts are added by scanning a QR fingerprint out-of-band (modeled on Bramble's BQP QR-code key agreement).
- **Forward secrecy** for session traffic where the design permits, following Bramble Transport Protocol's periodic session-key rotation. (v1 sealed-box delivery is *not* forward-secret on its own; this is a known limitation to revisit when adopting a ratcheting transport.)
- **Integrity:** bundles are content-addressed by hash; tampering changes the hash and is detected on reassembly. Sender authenticity is a separate inner signature.

## 7. Honest limits (the deal)

> In the genuinely empty north, delivery is measured in hours or occasionally days, because some gaps only close when a vehicle drives them. That is the cost of working where there is no infrastructure — and the UX must say so, plainly, rather than imitating the instant "sent" checkmark of SMS.

- A backgrounded iPhone is a **weak** relay (iOS suppresses background BLE advertising); it is a strong relay only with the app open or while charging. This is a platform limit we design *around* (anchor nodes), not one we can remove.
- Delivery receipts are themselves best-effort bundles and can be lost; absence of a receipt does not prove non-delivery.
- A message with no living path to its recipient before its TTL expires is simply lost. This is acceptable and must be visible.

## 8. Open questions (tracked, not yet answered)

- Spam / sybil resistance without a central authority (rate-limiting? proof-of-work? web-of-trust gating?).
- Whether and how to offer forward secrecy end-to-end given store-and-forward's long delays.
- Disappearing messages / local deniability for the device-seizure case (A4).
- Rendezvous-inbox metadata: even a "dumb" Tor blob store keyed by recipient pubkey leaks *that* a pubkey received something, and when.

## 9. Review cadence

This document is revisited at the start of every milestone (see [ROADMAP.md](../ROADMAP.md)) and whenever a transport, crypto, or routing decision is made. A change that weakens any property in §6 requires updating this file in the same commit.
