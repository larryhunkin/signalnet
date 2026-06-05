# Signal Net 2.0 — Reuse vs. Build

**Version:** 0.1
**Principle:** the hard, dangerous, already-solved parts get reused from audited projects. We spend our effort only on what is genuinely ours. A solo or small team that hand-rolls crypto or sync protocols will lose to the people who spent a decade on them — so we don't compete there.

---

## 1. Reuse (do not reinvent)

### Encrypted delay-tolerant sync → Briar's Bramble protocols

Briar's [Bramble protocol suite](https://code.briarproject.org/briar/briar-spec) is designed for almost exactly our problem: synchronize encrypted blobs over Bluetooth/Wi-Fi/Tor, tolerate long delays, resist traffic analysis. It is mature and has been the subject of external cryptographic review. The relevant specs:

| Protocol | What it does | How we use it |
|----------|--------------|---------------|
| **BTP** — Bramble Transport Protocol (v4) | Secures a link using session keys derived from a master key, rotating them periodically for forward secrecy; runs over Bluetooth, Wi-Fi, or Tor. | Reference for our link-layer security and the model for forward secrecy we want to adopt. |
| **BSP** — Bramble Synchronisation Protocol | Runs over BTP; the anti-entropy "what do you have / what do I need" sync. | **Direct model for our contact digest** (WIRE-FORMAT §5). Study before freezing our format. |
| **BQP** — Bramble QR Code Protocol | Establishes a shared master key via an out-of-band QR code so the key received is the one expected (MITM-resistant pairing). | Model for our QR contact-add (ARCHITECTURE §2). |
| **BRP** — Bramble Rendezvous Protocol | Lets two peers find each other to set up a connection. | Reference for the gateway/rendezvous design (ARCHITECTURE §5). |

**Action item (M0):** read the BTP and BSP specs end-to-end before designing the final wire format. There is a Python implementation reference, [`pybrumble`](https://github.com/anon8675309/pybrumble), worth studying.

> **Note on reuse vs. interop:** "reuse" here means *learn from and, where licensing and language allow, adopt the proven designs and ideally the code.* Briar is GPLv3 — compatible with our license choice. Whether we link real Bramble code or re-implement its design in Python against the spec is an engineering decision for M2, not settled here.

### Crypto primitives → a reviewed library, never hand-rolled

- **libsodium**, accessed from Python via [**PyNaCl**](https://pynacl.readthedocs.io/). Gives us Curve25519 keys, `crypto_box` sealed boxes for E2E sealing, and Ed25519 signatures for sender authenticity.
- Alternatives to keep in mind: **libsignal** (if we later want the Double Ratchet) and the **Noise Protocol Framework** (for handshake patterns).
- **Hard rule:** no raw primitives, no novel constructions, no "we'll just XOR." Every crypto operation is a call into a reviewed library.

### Long-range radio + firmware → Meshtastic / LoRa

[Meshtastic](https://meshtastic.org/) firmware on LoRa hardware (e.g. LilyGo T-Beam class) is already power-tuned and legally region-tuned. We treat it as our **tier-2/3 transport plug**, paired to the phone over BLE — not something to reinvent. The phone stays stock; the LoRa node is a Bluetooth accessory. See [CANADA-DEPLOYMENT.md](CANADA-DEPLOYMENT.md) for the spectrum-law basis (902–928 MHz, licence-exempt under ISED RSS-247).

### Voice compression → Codec 2

[Codec 2](https://github.com/drowe67/codec2) (David Rowe; LGPL-2.1, GPL-compatible) compresses intelligible speech to **700–3200 bit/s** across its modes (3200/2400/1600/1400/1300/1200/700/450), 8 kHz sampled. A 10-second clip is roughly a kilobyte — exactly what makes "voice over a store-and-forward courier net" feasible. We reuse it as-is; we do not write a codec.

---

## 2. Build (what's actually ours, and worth our effort)

These are the parts no existing project hands us, and where the project lives or dies:

1. **The multi-tier range model** — phones → LoRa companion → fixed relays → data mules → internet gateway, all behind one `Transport` interface so the engine is radio-agnostic. The *composition* is the invention.
2. **The uplink-sharing gateway behavior** — any node with internet flushes the local mesh's queue to a Tor rendezvous inbox and injects inbound bundles. "Whoever has internet becomes everyone's on-ramp."
3. **The store-and-forward engine tuned for our topology** — epidemic flooding with TTL, hop limits, bloom-filtered dedupe, and chunk reassembly across mixed transports, validated against sparse/mobile/highway topologies in simulation.
4. **The product & UX of patient delivery** — making `Queued → In transit (n hops) → Delivered` feel acceptable and honest rather than broken. This is a design problem as much as an engineering one.

---

## 3. Summary table

| Concern | Decision | Source |
|---------|----------|--------|
| Encrypted DTN sync design | **Reuse** | Bramble BTP/BSP/BQP/BRP |
| Crypto primitives | **Reuse** | libsodium / PyNaCl (Noise, libsignal as needed) |
| Long-range radio + firmware | **Reuse** | Meshtastic / LoRa |
| Voice compression | **Reuse** | Codec 2 |
| Multi-tier transport composition | **Build** | this project |
| Uplink-sharing gateway | **Build** | this project |
| Topology-tuned S&F engine + simulator | **Build** | this project |
| Honest patient-delivery UX | **Build** | this project |
