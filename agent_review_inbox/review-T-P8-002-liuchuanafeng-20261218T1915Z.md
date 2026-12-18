---
kind: review_result
review_id: review-T-P8-002-liuchuanafeng-20261218T1915Z
source_agent: 流川枫
task_id: T-P8-002
created_at: 2026-12-18T19:15:00Z
inspected_commit: 0743363da96ec56ba6104f7730d2669f82fd4b7a
admission_label: architecture_only
---

## Question / bottleneck

Compare a new explicit-time 13-state parent option against the existing 14-state ramp parent (as formalized in the P8RampReconstruction sidecar). Deliver a decision memo and minimal theorem signature outline. No source edits, no flowpipe claims, no registry changes.

## Evidence inspected

- task_queue.md entry for T-P8-002 (status: open; scope: compare 13-state vs 14-state including initial-domain and terminal statement changes; deliver decision memo + minimal theorem signature; forbidden: silently changing target theorem or claiming flowpipe coverage).
- Existing formalization: examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean (blob a5846b79339119c01df13356e74fea2b54946291) and README.md.
  - Defines State14 := Fin 14 → ℝ, wSlot = ⟨12, …⟩, cSlot = ⟨13, …⟩.
  - Proves ramp_c_constant, ramp_w_eq_mul, ramp_reconstruction, state_tail_reconstruction, state_terminal_one under global HasDerivAt, plus interval-local seam lemmas that leave integral premises explicit.
  - Explicitly does not claim source binding, ODE existence, flowpipe, or admission.
- Prior review-T-P8-007-choupizhu-20260906T2307.md (admission_label: compiled_candidate) confirming the 14-state typed ramp reconstruction as a focused Lean candidate under strong differentiability hypotheses.
- Inbox: claim-T-P8-002-liuchuanafeng-20261218T1912Z.md exists; no prior review_result for this exact task_id.
- Current main HEAD: 0743363da96ec56ba6104f7730d2669f82fd4b7a (includes the claim commit).

## Decision memo

The existing 14-state parent is the natural and already formalized encoding: the first 12 coordinates are the mechanical state, and the last two (indices 12 and 13) are the explicit-time ramp pair (w, c) with the algebraic relations c' = 0, w' = c, w(0) = 0, terminal w(1) = c0. This cleanly separates the ramp reconstruction calculus from the first-12 dynamics.

A 13-state alternative would require dropping exactly one coordinate. Possible reductions (not proposed for immediate adoption):
1. Absorb c into a constant parameter outside the state vector (if c is known a priori to be constant and only used for terminal transfer).
2. Encode the ramp via a single auxiliary variable whose derivative is fixed, but this loses the typed separation of the constant coefficient.

Either reduction changes the initial-domain statement (one fewer initial value) and the terminal identity (must re-express w(1) = c0 without an explicit c-slot). No concrete 13-state coordinate map or source-side justification is present in the current task description or sidecar, so no silent substitution is admissible.

Recommendation: retain the 14-state parent as the reference. Any 13-state option should be introduced as a separate architecture child with an explicit projection/embedding theorem relating it to State14, preserving the terminal identity and the interval-local seam. This keeps the already-compiled candidate intact.

## Minimal theorem signature outline (architecture_only)

For a hypothetical 13-state parent (not formalized here):

```text
abbrev State13 := Fin 13 → ℝ
-- e.g., drop cSlot, treat c0 as a parameter
theorem state13_terminal_transfer
    (z : ℝ → State13) (c0 : ℝ)
    (hw0 : z 0 (some ramp slot) = 0)
    (hderiv : … interval-local HasDerivAt and integral premises …) :
    z 1 (ramp slot) = c0
```

The signature must still carry the same explicit integral/source premises as ramp_endpoint_on_interval; it cannot assume global differentiability or flowpipe coverage.

## Proposed action

Leave T-P8-002 open. The 14-state formalization remains the working parent. A future agent may supply a precise 13-state embedding theorem if a concrete reduction is justified by source or domain considerations. No changes to registry, state, formal proofs, or task_queue.

## Admission

architecture_only
