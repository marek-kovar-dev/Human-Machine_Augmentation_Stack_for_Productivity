SAFE
  → REQ_CHANGE
  → APPROVED_DOCK
  → DOCK_PRESENT
  → TOOL_PROCESS_OFF
  → MAIN_OFF
  → STORED_ENERGY_DISCHARGE
  → ENERGY_SAFE
  → LOAD_SUPPORTED
  → REQ_UNLOCK
  → UNLOCK
  → CLEAR
  → APPROACH_NEW
  → SEAT
  → LOCK
  → PRESENT
  → DWELL
  → AUX_ON
  → TOOL_IDENTIFIED
  → MANIFEST_VALID
  → TOOL_AUTHENTICATED
  → TOOL_AUTHORIZED
  → PAYLOAD_OK
  → CAL_OK
  → ENVELOPE_OK
  → MAIN_GRANT
  → STANDBY / ENABLE_ACTIVE
fault
  → application-defined protective SAFE state
  → isolate hazardous process energy as appropriate (V_TOOL_MAIN isolated)
  → inhibit further commanded assist
  → refuse NORMAL process unlock until required conjunction is restored
entrapment / entanglement / jam / dangerous load-bearing coupling
  → protective energy transition
  → establish / retain load support where required
  → independent MECHANICAL ESCAPE available

---

## 2. `specs/qualification-matrix.md`

```markdown
# Qualification Matrix and Test Protocol Outlines

> **Source:** *Human–Machine Augmentation Stack for Productive Sovereignty: Reference Architecture, Modular Distal Effectors, and Tiered Controls* (Section XV.E and Annex G).
>
> **Epistemic Tag `[S]` (*Design-Study / Illustrative Parameter*):** Criteria below are representative qualification pass/fail framing for architectural verification, not product specifications, validated performance claims, or declarations of regulatory conformity.

---

## 1. Illustrative Pass/Fail Qualification Matrix `[S]`

| Test Case | Illustrative Pass Condition | Related Protocol(s) |
| :--- | :--- | :--- |
| **Partial mate** | `V_AUX_ID` and `V_TOOL_MAIN` remain off until qualified `LOCK_OK ∧ PRESENT_OK` dwell completes | G-A, G-B |
| **AUX single fault** | No actuator, heater, or hazardous process-energy start or sustain | G-B |
| **MAIN enable** | Impossible before full enable conjunction (`G_MAIN`) is true | G-B, G-C |
| **Welded MAIN device** | Weld detected/mitigated; upstream isolation or equivalent active; normal unlock inhibited | G-B |
| **Malformed / stale / replayed safety PDU** | Default deny; no `ENABLE_ACTIVE` | G-C |
| **Unsigned / invalid T2 manifest** | `V_TOOL_MAIN` remains isolated (JSON schema validity alone does not assert `MANIFEST_VALID`) | G-C |
| **Wrong tool** | Zero `ENABLE_ACTIVE` occurrences in supervised qualification set (not a claim of zero residual risk) | G-C |
| **Dock absent** | Normal process unlock denied | G-D |
| **Residual energy** | Normal process unlock denied (electrical, pneumatic, spring, rotational, or thermal) | G-D |
| **Load unsupported** | Normal process unlock denied | G-D |
| **Jammed wearer / tool** | Independent mechanical escape remains operable without AP, L6, network, display, or haptic channel | G-A, G-E |
| **Ripcord under CPU / network fault** | Hazardous process energy transition and command inhibition remain local | G-E |
| **Interrupted update** | System transitions to `SAFE`; `V_TOOL_MAIN` isolated; known-good independent recovery path available | G-F |
| **Logger failure** | Rescue and safety actuation unaffected | G-E |
| **Class B gateway fault** | No Class B path can command production Tier 1–3 effectors | G-H |

---

## 2. Test Protocol Outlines (Annex G)

| Protocol | Domain | Qualification Scope |
| :--- | :--- | :--- |
| **Protocol G-A** | Mechanical Interface & Rescue | Mechanical mating, lock indication, rescue release, TCP repeatability, and mate/endurance cycling. Rescue tests cover contamination, gloves, one-hand use, constrained posture, and jam/load-bearing conditions. |
| **Protocol G-B** | Two-Stage Power Rails (`P1`) | `V_AUX_ID` energy limitation, return-path isolation/barrier behavior, backfeed and inductive transients (TVS/flyback), `V_TOOL_MAIN` off-state voltage verification, partial mating, reverse polarity, brownout, welded MAIN switching element, and upstream isolation. |
| **Protocol G-C** | Identity & Security (`P2`) | Malformed JSON outside L6, invalid signatures, T3 challenge-response failure, credential revocation, stale/replayed fixed-length safety PDU, wrong tool/session binding, expired calibration, and authorization expiry. |
| **Protocol G-D** | Dock Gating & Residual Energy (`P4`) | Normal process unlock requests outside approved docks, without physical load support, or with electrical, pneumatic, spring, rotational, and thermal hazards injected individually and in combination. |
| **Protocol G-E** | Safety & Human Factors (`P3` / HITL) | Physical Ripcord, emergency stop (where present), protective stop, mechanical escape, mode error, nuisance activation, inaccessible Ripcord, load-bearing poses, and simultaneous AP/network failure. |
| **Protocol G-F** | Firmware Maintenance | Update attempt during `ENABLE_ACTIVE`, update with residual energy, interrupted update, corrupt image, invalid signature, anti-rollback vs. known-good recovery conflict, and loss of the application processor. |
| **Protocol G-G** | Common-Cause Assumptions | Shared power supply failure, clock corruption, connector-ground fault, shared firmware component defect, diagnostic-path failure, and simultaneous thermal-enclosure faults. |
| **Protocol G-H** | Data-Plane Segregation (`L8`) | Production verification that raw Class A (neural/physiological) uplink is disabled by default and that no Class B (extracorporeal biological-computing) connection can close a control loop onto Tier 1–3 productive effectors. |

---

## 3. Minimum HITL Ablation Baseline (Section XV.C)

```text
Human | Exo + FixedTool | Exo + ModularTool | + Copilot | + sEMG
