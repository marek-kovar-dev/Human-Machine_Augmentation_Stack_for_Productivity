# Human–Machine Augmentation Stack for Productive Sovereignty

**Industrial tool-changer safety brought to the human body—where ML confidence never grants safety authority, safety MCUs never parse JSON or heap PKI, and mechanical rescue works gloved, one-handed, and under load.**

An open reference architecture for human-proximate modular distal effectors (EOAT), fault-contained safety islands, local shared control, and physically segregated neural/bio-compute data planes.

* **Author:** Marek Kovar (Independent Researcher)
* **Full Technical Manuscript (PDF, Dec. 2026):** [Download on Zenodo](https://doi.org/10.5281/zenodo.25367443)
* **Companion policy paper:** [10.5281/zenodo.21526826](https://doi.org/10.5281/zenodo.21526826)
* **Status:** Open Reference Architecture / Engineering Working Spec (`v1.0`) — *Informative engineering touchpoints only; not a declaration of conformity, SIL, PL, or HFT.*

---

![L0–L8 Human–Machine Augmentation Reference Architecture & Isolation Boundaries](figure-1-reference-architecture.jpeg)

> **Fig. 1.** L0–L8 human–machine augmentation reference architecture, fault-containment islands (Island P, Island C, and Island S), ISA/IEC 62443 safety conduit, P1–P4 distal EOAT energy/rescue boundaries, and physically segregated L8 data planes (Pipe O, Pipe A, and Pipe B).

---

**TL;DR for engineers:**

1. **Safety MCUs shall not parse JSON or run heap-based PKI inside the safety cycle** — only fixed-length PDUs over an ISA/IEC 62443 black channel.
2. **Instantaneous zero torque is not a universal safe state** on a load-bearing wearable — the Physical Ripcord is distinct from, and must never veto, an Independent Mechanical Escape.
3. **ML confidence is never a safety credential** — a high-confidence intent score does not inherit the authority of a hardwired interlock.

---

## Why This Exists

Contact-rich industrial work—maintenance, electronics/avionics rework, inspection, and field service—breaks under two common augmentation patterns:

1. **Single-purpose wearables** that lock the technician to one fixed distal tool and force awkward manual changeovers.
2. **Cloud- or ML-centric control stacks** that fold perception, biosignals, authorization, and safety interlocks into a single "intent confidence" score.

This specification treats the **human–tool–work loop** as the unit of engineering analysis. Human supervisory intent stays primary; machine learning may advise or estimate, but never inherits safety authority simply because its confidence is high.

The core technical contribution is a **human-proximate modular distal end-effector (EOAT) interface** that transfers industrial tool-changer discipline into a far harsher hazard regime—adjacent to skin, coupled to a floating human base, and requiring gloved, single-handed mechanical rescue under load.

---

## Core Engineering Rules (P1–P5 & Fault Containment)

### 1. Strict Safety Island (`Island S / L6`): No JSON, No Heap PKI

* **Fault-containment partitioning:** Compute is split into **Island P** (Application MCU/NPU/GPU for perception, ML copilot, wireless/model management, and non-safety manifest/PKI services), **Island C** (local inner motion/torque control and bounded virtual fixtures), and **Island S** (dedicated Safety MCU owning `L6`, hardwired lock/presence inputs, and hazardous-energy grants).
* **Zone & conduit boundary (ISA/IEC 62443-3-2):** `L6` **shall not** parse JSON, XML, unconstrained CBOR, or run general-purpose heap-based asymmetric cryptography inside the safety cycle. It consumes only bounded, fixed-length safety PDUs with explicit freshness, sequence counters, session/tool binding, and timeout/default-deny semantics over a black-channel assumption.

### 2. Two-Stage Energization & Energy Barriers (`P1`)

* `V_AUX_ID` (low-energy identity rail) and `V_TOOL_MAIN` (hazardous process rail) are physically and logically separated, including return-path isolation against backfeed, ground faults, and inductive transients.
* `V_AUX_ID` energizes only after hardwired `LOCK_OK ∧ PRESENT_OK` clears its contact-bounce dwell, and must remain physically incapable of driving an actuator, heater, or valve under credible single faults.
* `V_TOOL_MAIN` stays isolated until the full 9-term conjunction holds:

```text
G_MAIN = I ∧ M ∧ Au ∧ Aa ∧ L ∧ P ∧ Q ∧ C ∧ E
```

  *(TOOL_IDENTIFIED, MANIFEST_VALID, TOOL_AUTHENTICATED, TOOL_AUTHORIZED, LOCK_OK, PRESENT_OK, PAYLOAD_OK, CAL_OK, ENVELOPE_OK)*
* Off-state `MAIN` voltage is explicitly verified; a welded `MAIN` switching element triggers upstream isolation (or equivalent mitigation) and inhibits normal process unlock.

### 3. Four Non-Collapsible Identity States — Without Repair Lock-In (`P2`)

* `TOOL_IDENTIFIED`, `MANIFEST_VALID`, `TOOL_AUTHENTICATED`, and `TOOL_AUTHORIZED` cannot be collapsed into a single `TOOL_AUTH_OK` flag (*knowing which tool is attached ≠ genuine tool ≠ this operator is authorized to run it now*).
* Tool tiers scale by hazard (`T0` mechanical key → `T1` coded pins → `T2` MCU/UUID + signed manifest → `T3` hardware secure element + challenge-response + revocation/anti-rollback).
* **Anti-repair-monopoly requirement:** Cryptographic provenance must protect hazardous capability without creating accidental DRM lock-in that blocks inspection, mechanical repair, or legitimate component replacement. Offline servicing must work without cloud credentials.

### 4. Physical Ripcord vs. Non-Vetoable Mechanical Escape (`P3` & `P4`)

* **Instantaneous zero torque is not a universal safe state:** Dropping torque on a load-bearing wearable can cause a dropped-load, crush, or collapse hazard. The **Physical Ripcord** (local, single-action, non-networked) triggers an application-risk-assessed safe state and inhibits further commanded assist.
* **Independent Mechanical Escape:** Must remain operable **gloved, one-handed, in constrained access, and under load**. It cannot be vetoed by `L6`, a crashed application processor, tool-retention logic, display failure, network loss, or logger failure.
* **Dock-gated normal swap (`P4`):** Normal process unlock requires an approved dock, `MAIN_OFF`, `ENERGY_SAFE` (electrical, pneumatic, spring, rotational, thermal), and physical `LOAD_SUPPORTED`—while never vetoing emergency rescue.

### 5. Anti-Safety-Laundering & Floating-Base Honesty (`P5`)

* Reading a commodity encoder, IMU, camera, or sEMG channel inside a safety MCU does **not** make it safety-rated.
* Three safety times stay strictly separate: process-power removal (`t_P`), torque-safe transition (`t_T`), and safe-touch condition (`t_S`).
* **Wearable budget fall-through (`Path W / H / C`):** Wearable deployment (`Path W`) is valid only if the *complete* distal budget—latch, housing, redundant sensing, isolation contactors, cabling, service loop, and manual release—closes mass and inertia limits. If it does not close, the tool class falls through to hybrid cart/arm support (`Path H`) or a grounded cell (`Path C`).
* **Firmware resilience (NIST SP 800-193):** Safety firmware recovery must not depend on the application processor being repaired, and anti-rollback must never lock out a known-good emergency recovery image.

### 6. Three Physically Segregated Data Planes (`L8`)

* **Pipe O (Operational):** Telemetry, procedure state, and safety audit logs (distinguishing `RIPCORD`, `MECH_DECOUPLE`, `ESTOP`, `PROTECTIVE_STOP`, and `NORMAL_UNLOCK`). Logging is strictly subordinate to rescue.
* **Pipe A (Class A — Human Neural & High-Fidelity Physiological):** Covers clinical/research BCI and Class A-adjacent HD-sEMG streams. Defaults to ephemeral local buffers and local feature extraction with bulk raw uplink disabled. Intent outputs enter `L5` only as **supervised setpoints** and never bypass `L6`.
* **Pipe B (Class B — Extracorporeal Biological Computing):** Covers laboratory neuron–silicon infrastructure (e.g., CL1-class platforms). Physically isolated from Pipe O and Pipe A; prefers a physical **unidirectional data diode** for experimental export and **never** closes a control loop onto Tier 1–3 production effectors.

---

## Multi-Axial Deployability Tiers & Build Order

| Tier | Scope | Governance / Evidence Gate |
| :--- | :--- | :--- |
| **Tier 1** | Occupational exoskeletons, Path W/H/C modular tooling, local copilots, `L6` supervisor, `P1` two-stage power, `T0`–`T2` identity | Industrial machinery risk assessment (`ISO 12100`, `ASTM F48`, `ISO 10218` for Path C/H) |
| **Tier 2** | `T3` hardware-backed tool authentication, higher-DoF assist, bounded HD-sEMG intent | Controlled pilot evidence; EMG never sole high-energy enable channel |
| **Tier 3** | Invasive / dura-aware BCI | Strictly medical/research governance (e.g., FDA iBCI guidance); *"dura-preserving"* is an anatomical variable `[X]`, not workplace readiness |
| **Tier 4** | Class B extracorporeal biological computing | Laboratory infrastructure only; physically isolated from production effectors |

**Recommended engineering sequence:** Tools, fixtures, power barriers, mechanical rescue, safety supervision, and local shared control first → bounded sEMG second → invasive BCI strictly via clinical/research paths → biological computing remains lab-bound.

---

## Repository Layout

```text
.
├── README.md                                # Architecture overview (this file)
├── figure-1-reference-architecture.jpeg     # High-res L0–L8 & isolation block diagram
├── tool_manifest_example.json               # Annex B non-safety T2+ manifest example (RFC 8259)
├── state-logic.md                           # Annex C normal swap, fault, and rescue state logic
├── qualification-matrix.md                  # Section XV.C/E evaluation & Annex G test protocols
└── LICENSE                                  # Apache-2.0 license text
```

---

## Epistemic Notation & Standards Disclaimer

* **`[S]` (Design-Study / Illustrative Parameter):** Analytical relations, sizing budgets, and qualification criteria used for architectural framing—not validated product specifications.
* **`[X]` (Non-Industrial / Unestablished-Readiness Boundary):** Clinical or anatomical variables whose lab/clinical demonstration does not establish occupational reliability or industrial readiness.
* Referenced standards (`ISO 12100:2010`, `ISO 10218-1/2:2025`, `ISO/TS 15066:2016`, `ISO 13482:2014`, `ISO 13849-1:2023`, `IEC 62061`, `ISO 13850`, `IEC 60204-1`, `IEC 60947-5-5:2026`, `IEC 61800-5-2`, `ISA/IEC 62443-3-2`, `IEC TS 63074:2023`, `NIST SP 800-193`, `ASTM F3474-25 / F3527-24 / F3585-25ae1`, and FDA 2021 iBCI guidance) serve solely as informative engineering touchpoints.

---

## Related & Companion Works

This repository covers only the **engineering and systems-architecture specification**. For the economic rationale, governance principles, and philosophical origins behind productive sovereignty:

* **Full Technical Preprint (Zenodo):** M. Kovar, *Human–Machine Augmentation Stack for Productive Sovereignty: Reference Architecture, Modular Distal Effectors, and Tiered Controls*, Dec. 2026 — [doi:10.5281/zenodo.25367444](https://doi.org/10.5281/zenodo.25367444) *(concept DOI for all versions: [10.5281/zenodo.25367443](https://doi.org/10.5281/zenodo.25367443))*
* **Companion Policy & Economics White Paper (Zenodo):** M. Kovar, *A White Paper on Human Augmentation for Economy Productivity Shift, Human-Machine Interaction, Sovereignty and Individual Agency Preservation*, Jul. 2026 — [doi:10.5281/zenodo.21526826](https://doi.org/10.5281/zenodo.21526826) *(concept DOI for all versions: [10.5281/zenodo.21526825](https://doi.org/10.5281/zenodo.21526825))*
* **Origin & Governance Charter Repository:** [Declaration of Human Cybernization](https://github.com/marek-kovar-dev/human-cyborg-principles/blob/main/DECLARATION%20v1.0.md)

---

## Citation

```bibtex
@techreport{kovar2026augmentation_stack,
  author      = {Kovar, Marek},
  title       = {Human--Machine Augmentation Stack for Productive Sovereignty: Reference Architecture, Modular Distal Effectors, and Tiered Controls},
  year        = {2026},
  month       = dec,
  type        = {Engineering / Systems-Architecture Preprint},
  doi         = {10.5281/zenodo.25367444},
  url         = {https://doi.org/10.5281/zenodo.25367443}
}
```

## License

* Documentation, figures, and architectural specifications: **CC BY 4.0**
* Machine-readable artifacts (`tool_manifest_example.json`): **Apache-2.0** (see [`LICENSE`](LICENSE))
