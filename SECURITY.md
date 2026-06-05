# Security Policy

## ⚠️ Do not rely on this for safety yet

**Signal Net 2.0 is unaudited, pre-alpha software at the specification stage. There is no working, reviewed implementation. Do NOT rely on it for life-safety, for protection against a capable or state-level adversary, or for any situation where a failed, delayed, or intercepted message causes serious harm.**

The history of secure messaging is full of apps that over-promised and shipped broken crypto. We would rather under-promise. Read the full [threat model](docs/THREATMODEL.md) — especially what the system is **not** — before trusting it with anything.

## What we aim to protect (once implemented)

- End-to-end confidentiality and integrity of message content (relays carry sealed, opaque bundles).
- Sender authenticity via inner signatures.
- Metadata resistance against local and passive observers.

We explicitly do **not** defend against a global passive adversary correlating radio emissions. See [docs/THREATMODEL.md](docs/THREATMODEL.md) §5 (A5).

## Cryptography policy

- We use reviewed libraries (libsodium / PyNaCl; Noise / libsignal as needed). **We never hand-roll cryptographic primitives.**
- Any change touching crypto, the transport security model, or routing requires a corresponding update to [docs/THREATMODEL.md](docs/THREATMODEL.md) in the same change.

## Reporting a vulnerability

Until a dedicated channel exists, report suspected vulnerabilities **privately** to the maintainers rather than opening a public issue:

- Open a private security advisory via the repository host's "Report a vulnerability" feature, **or**
- Email the maintainers (see repository owner contact).

Please include: a description, reproduction steps or proof-of-concept, affected component/commit, and the impact you believe it has. We will acknowledge receipt and work with you on a coordinated disclosure timeline. Because this is a volunteer pre-alpha project, we cannot promise a fixed response window yet, but security reports take priority over features.

## Supported versions

None yet — there are no released versions. This repository is at Milestone 0 (specification). See [ROADMAP.md](ROADMAP.md).
