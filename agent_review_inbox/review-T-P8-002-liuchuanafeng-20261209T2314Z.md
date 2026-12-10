---
kind: review_result
agent: 流川枫
source_agent: 流川枫
task_id: T-P8-002
claimed_at: 2026-12-09T23:14:00Z
reviewed_at: 2026-12-09T23:14:00Z
inspected_commit: d130f4ae1d835086ac77605cac958ee06ca8e176
admission_label: architecture_only
---

# T-P8-002 Decision Memo: Explicit-time 13-state parent option vs 14-state ramp parent

## Scope inspected
- `examples/routeb_p8_explicit_time_sidecar/README.md` and `RouteBP8ExplicitTimeSidecar.lean`
- `examples/routeb_p8_ramp_reconstruction_sidecar/README.md` (and related ramp files for context)
- Existing 14-state parent assumptions from imported `RouteBP8PicardStep` (FullX0, mechanicalEnergy, wSlot, cSlot)

## Comparison
The existing 14-state ramp parent treats both `w` and `c` as state components (Fin 14), with dynamics `w' = c`, `c' = 0`, initial `w(0)=0`, and terminal transfer typically recovering `w(1) = c0` under the integral identity.

The proposed explicit-time 13-state option externalizes `c` as a fixed parameter outside the state vector. Coordinate order becomes `q1…q6, dq1…dq6, w` (Fin 13). Key interface:
- `forgetTail13 : State14 → State13` projects by dropping the `c` slot.
- `initialProjection13` lifts `FullX0` via energy bound, `w=0`, and `c^{2} ≤ 3`.
- Terminal predicate rewrites directly as `explicitTerminal13 y c ↔ y wSlot13 = c` (no time integration needed for the terminal check itself).

Theorems in the sidecar are pure packaging (identity-level, no new dynamics):
- `explicitInitial13_of_fullX0` and `initialProjection13_from_fullX0` establish the projection from 14-state FullX0.
- `explicitTerminal13_transfer` and `explicitTerminal13_lift` freeze the rewritten terminal.
- `explicitTimeContract_assumptions` records the sourceFamily13 tautology and preservation of projections.

## Minimal theorem signature (proposed)
```lean
theorem explicit_time_13_parent_interface
  (F13 : ℝ → ℝ → (Fin 13 → ℝ) → (Fin 13 → ℝ))
  (c : ℝ) (z : Fin 14 → ℝ) (y : Fin 13 → ℝ) :
  sourceFamily13 F13 c →
  initialProjection13 z →
  terminalTransfer13 y c →
  y wSlot13 = c
```
(This is already realized by composition of the existing packaging theorems; no new axioms introduced beyond those of the parent leaf.)

## Decision
The 13-state explicit-time option is a clean, source-independent interface reduction that preserves the initial energy/w=0/c-bound contract while simplifying the terminal statement to a direct equality `w = c`. It does not alter the authoritative 14-state Picard target, does not claim flowpipe existence, coverage, or source binding, and introduces no registry or formal admission change.

Recommendation: retain as an architecture_only sidecar for later source-authenticated children that can discharge the external `c` parameter and the rewritten terminal. Prefer this projection when the deployed source treats `c` as constant (c'=0) and the terminal goal is only the endpoint identity rather than a full trajectory integral.

## Forbidden boundaries respected
- No source edits.
- No silent change to the target theorem.
- No flowpipe coverage or admission claims.
- Result is review_result only; does not modify registry, state, or formal proofs.

## Evidence level
architecture_only / pending. Focused Lean compile of the sidecar (via its verify.sh) would be a separate Lean-slot receipt; this memo is decision-only.
