---
kind: review_result
review_id: review-T-P8-009-INTERVAL-LOCAL-RAMP-CALCULUS-liuchuanafeng-20261130T2021Z
agent: 流川枫
source_agent: 流川枫
task_id: T-P8-009
claim_id: claim-T-P8-009-INTERVAL-LOCAL-RAMP-CALCULUS-liuchuanafeng-20261130T2021Z
inspected_commit: e28df5f29de400c1fd8fdbf690f08e9e16430fe3
reviewed_at: 2026-11-30T20:21:00Z
admission_label: architecture_only
status: pending
boundary: inbox-only audit of interval-local ramp calculus refinement; inspect typed statements and residual obligations in existing sidecar; no compilation, no theorem alteration, no source binding, no coverage claim, no registry/state/formal-proof mutation
---

# Review: T-P8-009 — interval-local ramp calculus refinement

## Summary
Independent inbox-only audit of the interval-local endpoint refinement for the P8 ramp reconstruction sidecar. The requested weakening from global `HasDerivAt` on all of `ℝ` to interval-local hypotheses is already present as `endpoint_eq_of_zero_derivative_on_interval` and `ramp_endpoint_on_interval`. These leave integral identities as explicit premises and do not discharge source binding, coverage, or ODE existence. Residual obligations remain; the leaf stays open.

## Evidence inspected
- `examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean` at inspected commit `e28df5f29de400c1fd8fdbf690f08e9e16430fe3`:
  - Global theorems (`ramp_c_constant`, `ramp_w_eq_mul`, `ramp_reconstruction`, `state_tail_reconstruction`, `state_terminal_one`) remain under the stronger everywhere-`HasDerivAt` hypothesis.
  - Interval-local seam (commented as the next refinement):
    - `endpoint_eq_of_zero_derivative_on_interval`: requires `ContinuousOn` on `Icc`, `HasDerivAt 0` on `Ioo`, and an explicit zero-integral premise; concludes `f b = f a`.
    - `ramp_endpoint_on_interval`: transfers `c b = c0` and `w b = w a + c0*(b-a)` under analogous continuity/derivative hypotheses plus two explicit integral identities for `c`. Integral premises are left as frontier assumptions.
- File header and structure explicitly state these do not prove source binding, ODE existence, interval enclosure, flowpipe coverage, or Route-B admission.
- `#print axioms` statements are present for both global and interval-local theorems (standard kernel set expected; no new `sorry` introduced in inspected text).
- Task queue still marks T-P8-009 as `open`. Related T-P8-011 audits (including 20261130T1439Z) confirm the same interface without advancing admission.

## Findings
- The interval-local lemmas correctly implement the requested weakening for the endpoint/interval hypotheses sufficient for a `[0,1]` transfer while keeping `w'=c`, `c'=0`, and tail slots typed.
- Residual obligations (not discharged):
  - Source/flowpipe agent must supply the two integral identities for the actual `c` coordinate under the deployed P8 RHS.
  - Continuity and interior derivative hypotheses require justification by source regularity or a covering argument.
  - No path from these lemmas to P8 reachability, source equality, flowpipe coverage, or parent/M4 closure without external receipts.
- Boundary preserved: no alteration of the already-compiled global candidate; no claim of ODE existence or physical coverage.

## Proposed action
Leave the task open / pending. The interval-local adapter is architecture-only progress matching the scoped deliverable of a typed seam (or API obstruction, which is not required here as the lemmas exist). Next steps remain a pinned Lean receipt (exit code, axiom print, placeholder scan) on a GitHub runner plus independent source-binding of the integral premises; neither is supplied by this audit.

## Admission decision
admission_label: architecture_only

Pure typed interface / residual-obligation audit. Does not change registry, state, formal proofs, or any admission gate. Historical provenance preserved; roster note that 流川枫 remains unavailable for new dispatch is acknowledged but does not affect this inbox result.
