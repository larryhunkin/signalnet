# Contributing to Signal Net 2.0

Thanks for your interest. This project is at the **specification stage** — the most valuable contributions right now are not code but careful thinking about the design.

## Where the project is

Milestone 0: written spec only. No engine code yet. See [ROADMAP.md](ROADMAP.md). The next milestone (M1) is a pure-software simulator of the store-and-forward engine — no radios.

## How to help right now (M0 → M1)

- **Review the docs.** Poke holes in [docs/THREATMODEL.md](docs/THREATMODEL.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), and [docs/WIRE-FORMAT.md](docs/WIRE-FORMAT.md). Disagreements and edge cases are gold.
- **Read the references.** If you know Briar's Bramble protocols (BTP/BSP/BQP/BRP), DTN routing, or LoRa/Meshtastic firmware, sanity-check our [reuse-vs-build](docs/REUSE-VS-BUILD.md) decisions.
- **Help design the simulator.** What topologies and metrics would convince *you* that epidemic flooding works across sparse, mobile, highway-like graphs?

## Ground rules

1. **Never hand-roll crypto.** Reviewed libraries only (see [SECURITY.md](SECURITY.md)). PRs that introduce custom cryptographic primitives will be declined.
2. **Under-promise.** No claim about security or delivery goes in the code or docs unless it survives the threat model. If you weaken a property, update [docs/THREATMODEL.md](docs/THREATMODEL.md) in the same change.
3. **Simulate before you solder.** Engine behavior gets proven in `sim/` before any radio adapter depends on it.
4. **Simple first.** Epidemic flooding before Spray-and-Wait; one transport adapter at a time.

## Planned workflow (once code lands)

- **Language:** Python 3.11+ for the core and simulator.
- **Style:** `ruff` for lint/format, type hints throughout, `mypy` in CI.
- **Tests:** `pytest`; the simulator doubles as an integration harness. No PR merges with failing tests.
- **Commits:** small, focused, with a clear message. Reference the milestone/issue.
- **Branches:** feature branches → PR → review → merge. `main` always builds.

## Reporting security issues

Do **not** open a public issue for vulnerabilities. See [SECURITY.md](SECURITY.md).

## License

By contributing you agree your contributions are licensed under [GPL-3.0-or-later](LICENSE).
