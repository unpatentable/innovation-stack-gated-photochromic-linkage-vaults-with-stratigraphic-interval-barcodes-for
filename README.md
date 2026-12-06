# Stack-Gated Photochromic Linkage Vaults with Stratigraphic Interval Barcodes for Patient Matching

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Database Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=database-technologies)

---

### Why We Invented This Technology
Records about the same person cannot be reliably linked across separate health, benefits and civil-registry databases, so patients are treated on incomplete or wrong histories, vaccinations and TB/HIV follow-ups are lost, and eligible people are denied benefits or duplicated. This touches hundreds of millions of people: figures recalled from memory, not checked for this run, are roughly 850 million people with no official ID (World Bank), hospital duplicate-record rates of around 8-18%, and cross-organisation match rates as low as about 50% (Pew). If nothing changes, the cost is repeated tests, medication errors, wasted aid and unreliable disease surveillance. It is newly addressable because learned entity-matching models (including language-model matchers that cope with transliteration, nicknames and missing fields) and practical privacy-preserving linkage (private set intersection, Bloom-filter encodings hardened against attack, secure enclaves) now make accurate matching possible without pooling raw identities into one risky central database.

### The Innovation
## Abstract
This concept links records about the same person across independently run databases without storing any link table. Each site encodes every record as a fixed-size vault of pseudorandom bytes. A cross-site link behaves like a photo-switchable bond. It forms only while a quorum of key-holders that stores no person data "illuminates" a purpose- and epoch-specific channel, and only if the agreement-minus-disagreement weight of two records' features clears a threshold enforced by Reed–Solomon decoding. Pairs below the first threshold reveal nothing, not even partial similarity. Borrowing from geological exploration, name-free interval patterns between life events act as stratigraphic markers that promote uncertain "prospects" to bonds. Remaining prospects are "cored" at the next patient encounter, and bonds vanish when the channel key is destroyed.

## Background & Prior Work
Privacy-preserving record linkage usually encodes identifiers as Bloom filters (Schnell, Bachteler and Reiher, 2009) sent to a linkage unit. Those encodings preserve similarity for whoever holds them, enabling graph-matching attacks (Vidanage et al., 2020), and the unit accumulates a standing link table. MainSEL computes match scores under secure multi-party computation, which needs interactive computation between sites. Convertible pseudonyms (Camenisch and Lehmann, 2015) presuppose an exact shared identifier. Fuzzy vaults were applied to approximate string matching for linkage by Mullaymeri and Karakasidis (2021), and an OKVS-based multi-threshold vault was published for biometric authentication (2026). Event-based linkage without names (BMC Health Services Research, 2007) pairs single events by date. Temporal linkage (Ranbaduge and Christen, 2018) still sends Bloom filters to a linkage unit.

This concept differs in four ways: vault points are keyed with epoch-scoped threshold-OPRF tokens, the decoding radius acts as a signed evidence-weight gate, offset-invariant interval features are added, and links are never persisted.

## Competitive Landscape & Strategic Edge
Current options are commercial deterministic tokenisation, national master patient indexes and OpenHIE-style client registries, open probabilistic tools such as Splink, and academic toolkits such as anonlink and MainSEL. They share four blind spots:

- **Links as stored facts:** a link is kept permanently, where it could be an expiring capability re-derived on demand.
- **Visible similarity:** whoever compares encodings sees partial similarity for every pair, including non-matches.
- **Narrow evidence:** matching relies on names and dates, ignoring the interval structure of a person's events, which survives transliteration and calendar errors.
- **Unused encounters:** the patient's next visit is not used as a cheap, consented resolution step.

The strategic edge is a design that runs offline-tolerant on commodity hardware, needs no trusted linkage unit, and leaves no central artefact worth seizing.

## Core Concept
**Principle.** A photo-switchable bond has a stable dark isomer, a bonded isomer reached only under one wavelength, thermal relaxation, wavelength orthogonality and fatigue. Each property is implemented cryptographically:

- **Dark state:** every record exists across sites only as a vault indistinguishable from random bytes.
- **Wavelength:** a channel λ = (purpose, member sites, epoch) with its own threshold key κ_λ.
- **Bonded state:** a secret σ shared by exactly two records.
- **Relaxation:** destruction of κ_λ.

**Illumination.** Five independent "lamp" nodes (for example a ministry, a professional council, a civil-society ombud and two custodians) hold 3-of-5 Shamir shares of κ_λ, created per channel by distributed key generation. They run a threshold 2HashDH oblivious PRF (Jarecki et al., 2017) over a prime-order group as specified in RFC 9497. A site blinds H1(f) for each distinct feature value f, the lamps exponentiate, and the site unblinds and derives the token τ_f = H2(f, H1(f)^κ_λ). Lamps see only blinded group elements, hold no person data and authenticate channel members. They meter each site to a "photon budget" of about 1.2 times its count of distinct feature values per epoch. Requests can be batched and carried store-and-forward.

**Traces and stratigraphic barcodes.** Each site first applies local "moveout correction": Unicode transliteration to Latin script, a multilingual phonetic key (Beider–Morse or Double Metaphone), and conversion of local calendars to day numbers. Two feature classes follow.

- **Class S (signed):** name phonetic keys and order-free bigrams, birth year, month and day, and locality at two administrative levels.
- **Class U (marker):** features from the record's chronostratigraphic column, the ordered dates of marker events it holds. Markers are the person's own birth, deliveries or children's births, immunisations, and referral or specimen dates that leave traces in both databases. For adjacent and next-adjacent markers, the feature is (event-class pair, gap in whole weeks).

Like bed thicknesses in well-log correlation, gaps are invariant to systematic date offsets (calendar confusion, default-year errors, date-shifted extracts) and need no names. Each feature i receives μ_i = round(w_i⁺) points, where w_i⁺ = log2(m_i/u_i) is its Fellegi–Sunter agreement weight in bits.

**Vault construction.** For each record the encoder draws random polynomials P_low and P_high over GF(2^32), of degrees t_low−1 and t_high−1. The secrets σ_low and σ are hashes of their coefficients. Entries are stored in a two-level oblivious key-value store (three-hash XOR table).

- **Level 1** maps every alias of a feature to a per-feature seed. Aliases include birth day d−2…d+2, day–month swap, alternate transliterations and gap ±1 week.
- **Level 2** maps (seed, r), r = 1…μ_i, to a point.
- **Class S points** are (x, P_low(x), P_high(x)), masked with a pad PRF(τ, vault nonce).
- **Class U entries** are (x, P_high(x)) plus a 16-bit tag, masked with a pad that also depends on σ_low.

Spare capacity is random filler. Every vault is about 3 kB (design estimate) and carries a field-presence bitmask so decoders skip fields the encoder lacks. Tolerance is asymmetric: encoders store aliases and decoders probe one canonical key per feature, so tolerance adds no decoder-side errors.

**Stack gate.** Sites exchange vaults per tile over any channel, including removable media. A tile is a coarse stratum of roughly 2,000 records per site (overlapping five-year birth bands × sex × region, each record in two tiles). For each of its records and each foreign vault in the tile, the decoding site probes its class S features. It obtains n points, of which c are genuine and n − c are pseudorandom.

Berlekamp–Welch decoding recovers a polynomial of degree t − 1 exactly when 2c − n ≥ t. Agreeing weight minus disagreeing weight must reach t, and missing fields are erasures costing nothing. The decoder cannot tell which features agreed unless decoding succeeds, which a 64-bit check hash confirms.

Opening P_low yields a prospect and unmasks class U entries, whose tags reveal hits. Hits add genuine P_high points, while misses are dropped, the analogue of an unconformity. A bond forms when P_high decodes.

The threshold follows from the target posterior P: t_high = T ≥ log2(N_A·N_B/M) + log2(P/(1−P)). For N_A = N_B = 10^6, M = 5×10^5 and P = 0.999, T ≈ 31 bits, with t_low ≈ 20. A probed disagreement costs μ_i ≥ |w_i⁻| for name, date and locality features. The rule is therefore stricter than Fellegi–Sunter and precision-conservative under conditional independence.

**Coring and bond life cycle.** Prospects unresolved by markers are cored at the patient's next encounter. With consent, freshly supplied traces (mother's given name, phone, prior facility, a child's birth date) are tokenised and added to the stack. Confirmed bonds become "well ties" used to re-estimate m_i and u_i. A record that opens several vaults is demoted to prospect, enforcing one-to-one links.

On success the decoder returns the vault handle and HMAC(σ, "ack"). Both sites derive J = HKDF(σ, λ) as a channel-specific join key or record-request credential. The life cycle then mirrors the photo-switch:

- **Relaxation:** at epoch end (30–180 days for care channels, single use for research) lamps erase κ_λ shares and sites purge vaults and σ. The bond is re-derived from current data next epoch, which also repairs earlier errors.
- **Orthogonal wavelengths:** different channels yield unlinkable tokens.
- **Fatigue:** photon budgets cap switching.
- **Bleaching:** opt-out replaces a vault with random bytes.

An optional, non-essential physical embodiment is a patient-held card with a diarylethene photochromic patch, written by ultraviolet and erased by visible light, signalling consent to a reader. Its risks are readout-induced erasure and photofatigue.

## Physics & Logical Feasibility
The design is pure computation on commodity hardware. Three established facts carry it:

- **Shamir's bound:** fewer than t points on a degree t−1 polynomial reveal nothing about σ. Even a cheating member that discards its disagreeing features needs at least t bits of genuine agreement.
- **Reed–Solomon unique decoding:** e errors among n points are corrected when 2e ≤ n − t, which is the stated gate.
- **Threshold 2HashDH:** it is analysed under one-more Diffie–Hellman assumptions. Unmatched entries stay pseudorandom because their pads derive from unknown tokens.

Critical assumptions are that fewer than three lamps collude and that feature weights are estimated with correlated features down-weighted. Members can always test identities they already hold, which is inherent to any linkage. All timing, size and cost figures here are unmeasured design estimates.

## Implementation Readiness & Key Constraints
- **Phase 1 (months 0–9):** open reference library (encoder, decoder, lamp service) built on existing RFC 9497 and Reed–Solomon implementations, with simulation on synthetic multilingual data with injected errors.
- **Phase 2 (months 9–24):** two-to-five-site pilot under ethics approval, with clerical gold-standard review to measure sensitivity and precision.
- **Phase 3 (months 24–48):** independent cryptographic audit, a FHIR Patient $match-style facade and client-registry adapters.

The estimated workload is about 4×10^9 pair decodes per million-record site pair per epoch. At tens of microseconds each, that is roughly 30–60 core-hours, then incremental. Vault storage is about 3 GB per million records. Dependencies are lamp governance agreements, per-language transliteration tables, event-class mapping between sites, and weight estimation before well ties exist.

## Utility & Purpose
Patients in fragmented health systems are treated without their laboratory results, vaccination history or prior diagnoses, because clinics, hospitals, laboratories and social programmes cannot recognise the same person. National identity numbers are absent, contested or dangerous for refugees, migrants, stigmatised groups and people with HIV or tuberculosis. This design lets custodians link for a declared purpose and period without pooling identities. Immediate uses are continuity of care across referral networks, de-duplicated programme enrolment, loss-to-follow-up tracing, mother–infant record pairing, and linked cohorts for public-health research. Beneficiaries are patients, district health offices, humanitarian agencies and researchers who today rely on error-prone manual matching.

## Potential Applications & Impact
Beyond health, the same vaults serve civil registration reconciliation, benefits portability, humanitarian family reunification, and cross-agency statistics where law forbids a common identifier. In research, expiring channel-specific join keys allow one-off cohort linkage without leaving a reusable crosswalk.

As an enabling technology, stack-gated vaults give federated analytics and learning the missing entity-alignment step. Interval barcodes offer a script-independent evidence class for any entity resolution over event data, including pharmacovigilance and registry merging. Longer term, treating a link as a re-derivable, expiring capability could shift data-protection practice from governing identity stores to governing illumination: who may switch which channel on, for how long, and with what budget.

## Market/Adoption Feasibility (If Applicable)
Costs are dominated by software engineering, audit and pilot governance, estimated at 10–20 million US dollars to a production-grade open release, far below the ceiling. Per-site hardware is a commodity mini-PC or existing server, and lamps are small virtual machines. Adoption enablers are published OPRF standards, mature Reed–Solomon libraries, FHIR interfaces and existing health-information-exchange communities. Barriers are institutional: convening independent lamp operators, legal recognition of expiring links, and operator training for coring workflows. Because nothing is patented and no vendor holds the keys, ministries and NGOs can adopt it without lock-in, and commercial integrators can sell deployment and support.

## Risk & Counterarguments
- **Recall:** the gate is precision-conservative, so heavily corrupted records become prospects or misses. Tile-key errors (sex, birth band, region) prevent comparison despite overlapping tiles.
- **Weights:** estimates assume conditional independence, and correlated features could overstate evidence.
- **Relatives:** twins and co-resident relatives share markers and need coring.
- **Leakage:** prospects expose interval coincidences to the decoding member. A member with a large identified list can test those identities within its budget.
- **Collusion:** three colluding lamps defeat channel separation.
- **Instability:** epoch re-derivation costs compute and may flip borderline links, which clinical workflows must tolerate.
- **Legal:** regulators may still treat vaults as personal data, so consent, purpose limitation and opt-out handling need local review. Channels must never be opened for policing or immigration enforcement.

## Open Questions & Future Research Directions
Measured sensitivity and precision on real multilingual data are the first unknown. Further questions are:

- Whether list decoding (Guruswami–Sudan) can soften disagreement penalties toward true Fellegi–Sunter asymmetry without weakening the Shamir floor.
- Formal leakage proofs for the two-level store and presence bitmask.
- Optimal alias sets per language and calendar.
- Entropy and stability of interval features across populations.
- Malicious-secure variants with verifiable lamp responses.
- Sub-quadratic candidate generation that preserves sub-threshold silence.
- Multi-site bonds beyond pairs, and governance models for lamps.

Commercial adaptations include managed lamp services, hardware-backed key shares, and extension to organisation or address matching.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art is fuzzy-vault record linkage (Mullaymeri and Karakasidis: https://ceur-ws.org/Vol-2840/paper14.pdf), which, per the search summary, covers approximate string matching without field weights. The OKVS-based multi-threshold biometric vault (https://www.computer.org/csdl/journal/tq/2026/02/11222772/2bgxbADGW9a) anticipates the storage primitive. Neither search result shows the following elements:

- Vault points keyed by epoch-scoped threshold-OPRF tokens, so vaults are random without illumination and expire with the key.
- The decoding radius used as a signed evidence-weight gate with missing-as-erasure and a prospect/bond pair of thresholds.
- Offset-invariant interval markers unlocked only by the prospect secret.
- Links as transient capabilities resolved by encounter-time coring.

This assessment rests on three searches and abstracts, not full-text review.

## References & Prior Art Checks
From recall:
- Fellegi and Sunter, "A Theory for Record Linkage" (1969).
- Juels and Sudan, "A Fuzzy Vault Scheme" (2002).
- Schnell, Bachteler and Reiher, Bloom-filter linkage (2009).
- Camenisch and Lehmann, "(Un)linkable Pseudonyms for Governmental Databases" (2015).
- Jarecki, Kiayias, Krawczyk and Xu, TOPPSS (2017).
- RFC 9497, OPRFs using prime-order groups (2023).
- Garimella et al., oblivious key-value stores (2021).
- Vidanage et al., graph matching attack on PPRL (2020).
- Irie, "Diarylethenes for Memories and Switches" (2000).

**Prior art searched:**
1. Query: `"fuzzy vault" OR "Reed-Solomon" "privacy-preserving record linkage" threshold secret sharing Fellegi-Sunter weights`
   - [Using Fuzzy Vaults for Privacy Preserving Record Linkage](https://ceur-ws.org/Vol-2840/paper14.pdf)
   - [A Two-Party Private String Matching Fuzzy Vault Scheme](https://dl.acm.org/doi/pdf/10.1145/3412841.3442079)
   - [Fuzzy Vault Revisited](https://www.computer.org/csdl/journal/tq/2026/02/11222772/2bgxbADGW9a)
2. Query: `threshold "oblivious pseudorandom function" "record linkage" patient matching tokens rate-limited dictionary attack`
   - [Cryptographic Foundations of Pseudonymisation for Personal Data Protection](https://www.mdpi.com/2410-387X/10/2/18)
   - No direct hit for threshold-OPRF patient-matching tokens.
3. Query: `record linkage using inter-event intervals OR "event dates" sequence patterns "without personal identifiers" privacy-preserving longitudinal encounter dates birth spacing`
   - [Event-based record linkage in health and aged care services data](https://link.springer.com/article/10.1186/1472-6963-7-154)
   - [Privacy-Preserving Temporal Record Linkage](https://users.cecs.anu.edu.au/~Peter.Christen/publications/ranbaduge2018icdm.pdf)
   - [Mainzelliste SecureEpiLinker (MainSEL)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8896632/)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/stack-gated-photochromic-linkage-vaults-with-stratigraphic-interval-barcodes-for-patient-matching)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-stack-gated-photochromic-linkage-vaults-with-stratigraphic-interval-barcodes-for-patient-matching)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-stack-gated-photochromic-linkage-vaults-with-stratigraphic-interval-barcodes-for-patient-matching)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Stack-Gated-Photochromic-Linkage-Vaults-with-Stratigraphic-Interval-Barcodes-for-Patient-Matching.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Stack-Gated-Photochromic-Linkage-Vaults-with-Stratigraphic-Interval-Ba.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Stack-Gated-Photochromic-Linkage-Vaults-with-Stratigraphic-Interval-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/6jHRdXZ0-rdsX1vBCNDwUGdLVIsToX_T3vFHbShrl-Q)
- [View Implementation Guide on Arweave](https://arweave.net/0jEeUm3s0o5lsz2Y5BBefv2-ePXFXPVuF2_UeK_Eq28)

**Suggested Citation:**
> Unpatentable.org (2026). *Stack-Gated Photochromic Linkage Vaults with Stratigraphic Interval Barcodes for Patient Matching.* Defensive Publication Series.
> https://unpatentable.org/innovation/stack-gated-photochromic-linkage-vaults-with-stratigraphic-interval-barcodes-for-patient-matching

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Database Technologies",
  "published": "2026-12-06",
  "arweave_main_tx": "6jHRdXZ0-rdsX1vBCNDwUGdLVIsToX_T3vFHbShrl-Q",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "0jEeUm3s0o5lsz2Y5BBefv2-ePXFXPVuF2_UeK_Eq28",
  "value_unlocked": "$55B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
