# Swap, Safety, and Rescue State Logic

> **Source:** *Human–Machine Augmentation Stack for Productive Sovereignty: Reference Architecture, Modular Distal Effectors, and Tiered Controls* (Section III, Section V.H, Section XIV, and Annex C).
>
> **Scope Notice:** This specification defines architectural state transitions and fault-containment boundaries. It is not a declaration of conformity, SIL, PL, HFT, or regulatory approval.

## 1. Default Main-Rail Enable Conjunction (`G_MAIN`)

`V_TOOL_MAIN` remains isolated until the full 9-term enable conjunction is satisfied:

    G_MAIN = I ∧ M ∧ Au ∧ Aa ∧ L ∧ P ∧ Q ∧ C ∧ E

Where `I = TOOL_IDENTIFIED`, `M = MANIFEST_VALID`, `Au = TOOL_AUTHENTICATED`, `Aa = TOOL_AUTHORIZED`, `L = LOCK_OK`, `P = PRESENT_OK`, `Q = PAYLOAD_OK`, `C = CAL_OK`, and `E = ENVELOPE_OK`. `IDENTITY_CHAIN_OK` may exist as an internal conjunction but is not a fifth observable identity state, and `TOOL_AUTH_OK` is forbidden as a replacement for the four non-collapsible identity states.

Low-energy identification power (`V_AUX_ID`) is enabled only after hardwired `LOCK_OK ∧ PRESENT_OK` remains stable across the qualified contact-bounce dwell.

## 2. Dock-Gated Normal Swap Sequence (Annex C & Section V.H)

Normal process exchange is intentionally stricter than emergency rescue decoupling:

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

`ENERGY_SAFE` covers relevant electrical, pneumatic, hydraulic, spring, rotational, gravitational, and thermal hazards. `LOAD_SUPPORTED` is a physical condition and shall not be reduced to a software flag. Safe-touch time (`t_S`) shall never be collapsed into process-power removal (`t_P`) or torque-safe transition (`t_T`).

## 3. Fault Transition Logic

    fault
      → application-defined protective SAFE state
      → isolate hazardous process energy as appropriate (V_TOOL_MAIN isolated)
      → inhibit further commanded assist
      → refuse NORMAL process unlock until required conjunction is restored

## 4. Independent Mechanical Escape & Event Traceability

Rescue override is a physical decoupling path, not a software override of hazardous process interlocks:

    entrapment / entanglement / jam / dangerous load-bearing coupling
      → protective energy transition
      → establish / retain load support where required
      → independent MECHANICAL ESCAPE available
      → rescue does not depend on AP, L6, network, display, or haptic channel

Pipe-O event records distinguish at minimum `RIPCORD`, `MECH_DECOUPLE`, `ESTOP` (where present), `PROTECTIVE_STOP`, and `NORMAL_UNLOCK` (along with welded-contactor detections and firmware recovery). Logging failure or power loss shall never block the Physical Ripcord or independent mechanical escape.
