# Signal Net 2.0 — Canada Deployment Realities

**Version:** 0.1. Deployment target: Canada — the far north, remote highways, and dense towns.

> ⚠️ **Spectrum law changes. Verify current ISED rules before any real rollout.** The summary below reflects RSS-247 Issue 4 (February 2025) at the time of writing and is not legal advice.

---

## 1. Spectrum: LoRa is licence-exempt at 902–928 MHz

The 902–928 MHz band is **licence-exempt** in Canada under **ISED RSS-247** ([Radio Standards Specification RSS-247](https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-equipment-standards/radio-standards-specifications-rss/rss-247-digital-transmission-systems-dtss-frequency-hopping-systems-fhss-and-licence-exempt-local), Issue 4, Feb 2025). Equipment certified to RSS-247 is exempt from licensing under section 15 of the Radiocommunication Regulations.

This is the band **Meshtastic calls the "US" region (915 MHz)**, and it covers Canada — both fall in ITU Region 2 and adopt the FCC Part 15 / RSS-247 framework for this band. That licence-exempt status is exactly what makes tiers 2 and 3 (LoRa companion nodes and fixed relays) legally viable without a spectrum licence.

**Action item before rollout:** confirm the current RSS-247 issue, duty-cycle/power limits, and that any deployed hardware carries valid ISED certification.

---

## 2. Cold and darkness break naïve solar relays

A fixed tier-3 relay in the far north faces two compounding problems:

- **Batteries sag in deep cold.** Lithium chemistries lose usable capacity and can be damaged by charging below freezing.
- **Solar barely charges in a far-north winter** — short days, low sun angle, snow cover, and weeks of twilight.

**Design implications for fixed relays:** oversized battery banks or wired/grid power; cold-rated enclosures and battery chemistries (or heated battery compartments); and siting that prefers existing powered structures (gas stations, lodges, town-edge buildings) over standalone solar posts wherever possible.

---

## 3. Highway contact windows are short — which is where range earns its keep

Two vehicles passing at combined highway speed share only **seconds** of radio contact. Two consequences:

- **LoRa's long range directly buys a longer contact window** — more range means the two nodes are within reach for more seconds, so more chunks transfer per encounter. This is precisely where LoRa beats phone-only BLE.
- **A parked fixed relay shines**, because it has all the time in the world to catch a passing vehicle's burst. A relay at a rest stop or junction turns a highway into a chain: each passing car drops off and picks up bundles.

This is also why **chunking matters** (WIRE-FORMAT §3): a message that must transfer in one shot would fail in a 3-second window, but a message that trickles a few chunks per encounter eventually completes across many encounters.

---

## 4. Starlink is the northern on-ramp

Treat **any Starlink-equipped node** — a cabin, a truck, a town hub — as a **first-class internet gateway** (tier 5). Up north this is often the *only* on-ramp for a whole region, and the uplink-sharing design (ARCHITECTURE §5) means a message from someone who never touched the Starlink node still gets out, because it hopped there first.

---

## 5. The honest limit (state it in the UX)

> In the genuinely empty north, delivery is measured in hours or occasionally days, because some gaps only close when a vehicle physically drives them.

That is the deal for working where there is no infrastructure. The product must say so plainly rather than imitating SMS's instant checkmark. See [THREATMODEL.md](THREATMODEL.md) §7 and the honest-status UX in [ARCHITECTURE.md](ARCHITECTURE.md) §6.

---

## Sources

- [ISED RSS-247 — Digital Transmission Systems, Frequency Hopping Systems and Licence-Exempt LAN Devices (902–928 MHz et al.)](https://ised-isde.canada.ca/site/spectrum-management-telecommunications/en/devices-and-equipment/radio-equipment-standards/radio-standards-specifications-rss/rss-247-digital-transmission-systems-dtss-frequency-hopping-systems-fhss-and-licence-exempt-local)
- [RSS-247 Issue 4 (Feb 2025) publication notice — RABC](https://www.rabc-cccr.ca/ised-radio-standards-specification-rss-247-issue-4-february-2025-digital-transmission-systems-frequency-hopping-systems-and-licence-exempt-local-area-network-devices-in-902-928-mhz-2400/)
- [Meshtastic LoRa region configuration](https://meshtastic.org/docs/configuration/radio/lora/)
