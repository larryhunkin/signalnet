# Signal Net 2.0 — Wire Format (Bundle & Chunk)

**Version:** 0.1 (DRAFT — not frozen). Field sizes below are a *starting proposal* to be validated in the M1 simulator and checked against Bramble's BSP before any radio adapter depends on them. **Do not treat this as a stable on-the-wire spec yet.**

---

## 1. Two units: the Bundle and the Chunk

- A **Bundle** is the unit the store-and-forward engine stores, dedupes, floods, and expires. It is content-addressed (its ID is a hash of its bytes) and end-to-end sealed.
- A **Chunk** is a fragment of one logical message, sized to fit a single transport frame (one BLE advertisement or one LoRa frame). Many chunks reassemble into one message.

A bundle carries exactly one chunk's worth of sealed payload, so on small transports "bundle" and "chunk" are effectively the same physical packet. On larger transports (GATT, Tor) several chunks may move in one transfer, but each remains independently addressable.

---

## 2. Design constraints driving the sizes

| Transport | Usable payload per frame | Implication |
|-----------|--------------------------|-------------|
| BLE legacy advertising | ~20–27 bytes (31 total minus headers) | The header must be tiny; a chunk payload may be only a handful of bytes here |
| BLE 5 extended advertising | up to 255 bytes (single), ~1650 chained | Comfortable for a full small chunk |
| BLE GATT connection | effectively unbounded (MTU-negotiated, streamed) | Used for anything that won't fit an advertisement |
| LoRa frame (Meshtastic-class) | ~200+ bytes typical, region/SF-dependent | One chunk per frame |

Because the smallest transport (legacy advertising) is so tight, the **routing header is kept minimal** and large fields (recipient key, signatures) live *inside* the sealed payload, which only the endpoints parse — not every relay.

---

## 3. Chunk structure (logical)

```
chunk = [ msgID | chunkIndex | chunkCount | payloadBytes ]
```

| Field | Proposed size | Meaning |
|-------|---------------|---------|
| `msgID` | 16 bytes | Random per message; ties a message's chunks together. Also the reassembly key. |
| `chunkIndex` | 2 bytes (uint16) | 0-based index of this chunk. Caps a message at 65,536 chunks — far more than v1 needs. |
| `chunkCount` | 2 bytes (uint16) | Total chunks in the message, for reassembly completeness checks. |
| `payloadBytes` | variable | A slice of the sealed message ciphertext. |

The whole chunk above is what gets **sealed** and wrapped as a bundle; relays do not parse `msgID`/`chunkIndex` from plaintext — they operate on the bundle header (§4).

---

## 4. Bundle structure (what a relay actually handles)

A relay must dedupe, expire, and bound-hop **without decrypting**. So a thin clear-but-authenticated routing header rides alongside the sealed payload:

```
bundle = [ version | flags | bundleHash | recipientTag | ttlExpiry | hopCount | hopLimit | sealedPayload ]
```

| Field | Proposed size | Visible to relay? | Meaning |
|-------|---------------|-------------------|---------|
| `version` | 1 byte | yes | Wire-format version; lets us evolve this doc safely. |
| `flags` | 1 byte | yes | Bit 0: is-delivery-receipt. Bit 1: extended-adv-required. Others reserved. |
| `bundleHash` | 16–32 bytes | yes | Content address = hash(sealedPayload + header-without-hopCount). Dedupe key. |
| `recipientTag` | 8 bytes | yes | A *truncated/blinded* recipient identifier for routing/inbox keying — **not** the full pubkey. Tradeoff between routability and metadata leakage is an open question (see THREATMODEL §8). |
| `ttlExpiry` | 4 bytes (uint32) | yes | Absolute expiry (Unix seconds). Past this, any node drops the bundle. |
| `hopCount` | 1 byte | yes | Incremented each forward. Excluded from `bundleHash` so the hash stays stable. |
| `hopLimit` | 1 byte | yes | Drop when `hopCount > hopLimit`. Bounds epidemic flooding. |
| `sealedPayload` | variable | **no** | `seal_to(recipient_pubkey, sign(sender_priv, chunk))`. Opaque to relays. |

**Why `hopCount` is excluded from the hash:** the hash must be stable as a bundle travels (it's the dedupe identity), but `hopCount` changes at every hop. Hashing everything *except* the mutable hop counter keeps the content address constant while still letting nodes bound propagation.

---

## 5. The contact digest (anti-entropy)

When two nodes meet, they first exchange a compact summary of what they hold so they only transfer what's missing.

```
digest = [ version | count | bundleHash_0 | bundleHash_1 | ... ]
```

For large outboxes a flat list is wasteful; the planned optimization is a **bloom-filter digest** ("here's a filter of everything I have; send me anything it doesn't match"). The exact scheme will be settled against **Bramble's BSP (Bramble Synchronisation Protocol)**, which solves precisely this problem and is the reference we study before freezing the format.

---

## 6. Delivery receipts

A delivery receipt is just another bundle with `flags` bit 0 set, addressed back to the original sender, carrying the acknowledged `msgID` in its sealed payload. It floods home the same way any bundle does — and, like any bundle, it is best-effort and may be lost.

---

## 7. Open items before freezing v1

- Final hash function and length (collision resistance vs. header bytes on tiny transports).
- `recipientTag` scheme: how much to reveal for routability without handing a captured relay a contact graph.
- Bloom-filter digest parameters (size, false-positive rate vs. wasted transfers).
- Compression: text is already tiny; voice is pre-compressed by Codec 2, so bundle-level compression is probably not worth it — to be measured.
- Replay handling: TTL + dedupe-by-hash cover most of it; confirm no edge cases in simulation.
