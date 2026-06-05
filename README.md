# Signal Net 2.0

**A delay-tolerant courier network for tiny messages — text and chunked compressed voice — encrypted end-to-end, carried device-to-device as phones come into range of each other, extended over kilometers by optional LoRa nodes, and flushed to the internet through any node that has a connection.**

> ⚠️ **Status: pre-alpha specification. No working code yet. Crypto is unaudited. Do NOT rely on this for life-safety or for protection against a capable adversary.** See [SECURITY.md](SECURITY.md) and [docs/THREATMODEL.md](docs/THREATMODEL.md).

---

## What it is

Signal Net is **not** a chat app that needs everyone online. It is the Pony Express, or pre-internet store-and-forward mail: a message hops from holder to holder, waits patiently when there's no next hop, and is "delivered" when it reaches the recipient or a gateway that can finish the trip over the internet.

Most users just run the app on a normal, over-the-counter phone. A few who carry a small LoRa radio — or who drive the highway — become the long-haul backbone for everyone else.

The whole system runs on one primitive: **the opportunistic hop.** A node holds a message until any app-running device comes within radio range. The moment they meet, they exchange a compact "what do you have / what do I need" digest, the message copies across, and now both carry it onward. No node plans a route. The message diffuses toward its destination through a chain of brief encounters.

## Where it's aimed

Canada — the far north, remote highways, and dense towns alike. The network has to work in two opposite conditions:

- **Dense places** (a town, a work camp, traffic at a junction): solved by phones alone over Bluetooth Low Energy. Reach comes from the crowd.
- **Sparse places** (200 km of empty highway, three cabins and no cell): the phone-only model breaks because two devices are never within range. That gap is crossed by longer-range LoRa radio, and where even that won't reach, by a vehicle physically carrying the message.

The same message travels both ways without knowing the difference, because the store-and-forward engine sits on top of whatever transport happens to be available.

## The five-tier range architecture

| Tier | What it is | Range per hop | Role |
|------|------------|---------------|------|
| **1. Phones (app only)** | BLE advertising + GATT | ~10–100 m | Baseline everyone has; local hops in any cluster |
| **2. LoRa companion node** | ~$25 pocket radio paired to phone over BLE | ~2–15 km | Long-range backbone; carried by some users / vehicles |
| **3. Fixed solar relay** | Always-on LoRa node at gas stations, rest stops, lodges | ~2–15 km, 24/7 | Stores messages, bridges quiet stretches |
| **4. Data mules** | A moving vehicle physically carrying stored messages | Unlimited | Crosses distances too big for any radio |
| **5. Internet gateway** | Any node touching cell, Wi-Fi, or Starlink | Global | Flushes the queue to the internet |

The phone stays over-the-counter at every tier. Tier 2's LoRa node is a Bluetooth accessory — like a headset — not a modification to the phone. Nothing is rooted.

## Design philosophy

1. **Reuse aggressively.** The hard, dangerous parts — encrypted delay-tolerant sync, crypto primitives, long-range radio firmware — already exist and are battle-tested. We stand on [Briar's Bramble protocols](docs/REUSE-VS-BUILD.md), a reviewed crypto library, and Meshtastic/LoRa. We do not hand-roll crypto.
2. **Simulate before you solder.** The store-and-forward engine is proven in a pure-software simulator of moving nodes *before* a single radio is involved. This de-risks the whole project for almost no cost.
3. **Under-promise.** The graveyard of secure-messaging apps is full of projects that over-claimed. We write the [threat model](docs/THREATMODEL.md) down first and respect it.
4. **Honest status.** The UX never fakes "sent." A message is `Queued → In transit (n hops) → Delivered`. Patient delivery only feels acceptable if the interface is honest that it's patient.

## Documentation

| Document | What's in it |
|----------|--------------|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | The five system layers, the Transport interface, the Bundle/chunk wire format, the store-and-forward engine, and the planned package layout |
| [docs/THREATMODEL.md](docs/THREATMODEL.md) | What it's good for, what it is **not**, adversaries, and honest limits |
| [docs/REUSE-VS-BUILD.md](docs/REUSE-VS-BUILD.md) | What we reuse (Bramble, libsodium, Meshtastic) vs. what's actually ours to build |
| [docs/WIRE-FORMAT.md](docs/WIRE-FORMAT.md) | The byte-level Bundle and chunk format |
| [docs/CANADA-DEPLOYMENT.md](docs/CANADA-DEPLOYMENT.md) | Spectrum law (ISED RSS-247), cold/solar realities, highway contact windows |
| [ROADMAP.md](ROADMAP.md) | Milestones M0–M6, each a thing that works and is demoable |
| [SECURITY.md](SECURITY.md) | Reporting, and the plain unaudited disclaimer |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to get involved |

## Planned stack

- **Core engine:** Python first (this repo) — the store-and-forward + bundle logic as a portable library, validated in simulation. A performance/on-device rewrite (Rust) is a later decision, not a v0 concern.
- **Crypto:** libsodium (via [PyNaCl](https://pynacl.readthedocs.io/)). Never raw primitives.
- **LoRa tier:** Meshtastic-compatible nodes (e.g. LilyGo T-Beam class) paired over BLE; reuse their firmware.
- **Fixed relay / gateway:** a headless build of the same core on a Raspberry Pi / always-on Linux box.
- **Rendezvous server:** a minimal encrypted blob inbox as a Tor hidden service. Dumb on purpose.

## Current state

This repository is at **Milestone 0**: the written specification. There is intentionally no engine code yet — the decision was to lock down the threat model, architecture, and wire format on paper before writing a line of Python. See [ROADMAP.md](ROADMAP.md).

## License

[GPL-3.0-or-later](LICENSE). Chosen for compatibility with Briar's Bramble (GPLv3) and to keep the network's security properties inspectable and free.
