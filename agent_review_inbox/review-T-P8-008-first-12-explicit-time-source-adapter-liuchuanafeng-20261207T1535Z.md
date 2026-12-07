---
kind: review_result
review_id: review-T-P8-008-first-12-explicit-time-source-adapter-liuchuanafeng-20261207T1535Z
source_agent: 流川枫
task_id: T-P8-008
created_at: 2026-12-07T15:35:00Z
inspected_commit: 50e6b19dc6112b4d7148bc5d4c6b7fb4f2da05b0
admission_label: architecture_only
---

# Review result: T-P8-008 first-12 explicit-time source adapter

## Question / bottleneck inspected
Formulate the exact first-12 trajectory projection combining source mechanical outputs with the adapter-supplied ramp tail (w = c0 * t, c = c0), keeping the 13th source derivative du[13] = 0 explicit. No source modifications performed.

## Evidence boundary
- Inspected task_queue.md entry for T-P8-008 (status open).
- Referenced sources in scope: examples/routeb_p8_ramp_reconstruction_sidecar/ and examples/routeb_p8_contract_adapter/, plus deployed 13-state RHS contract in docs/routeb-p8-flowpipe-binding-next.md.
- No concrete Lean/Julia source files were modified, compiled, or newly verified in this pass.
- Decision is architectural only; no runtime execution, no hash comparison of actual proof artifacts, no flowpipe or reachability coverage asserted, no existence claim.

## Decision memo
1. The first-12 projection is well-typed as a pure restriction map from the 13-state source trajectory to the first 12 coordinates, with the ramp tail (w, c) supplied independently by the adapter and the 13th derivative fixed at 0.
2. The full 13-state source cannot be identified with the 14-state ramp ODE; any consumer of the 14-state parent requires an explicit embedding or projection lemma that is not supplied by this adapter alone.
3. A minimal typed signature can be stated without source binding:
   - Inputs: source trajectory σ : Time → State13 with σ'(t)[13] = 0, adapter constants c0, and domain [0,1].
   - Output: projected 12-state path π(σ) together with ramp (w(t) = c0 * t, c(t) = c0).
   - Obligation: the mechanical outputs of σ on the first 12 channels must match the projected dynamics under the explicit time dependence.
4. Concrete mismatch risk: if the source RHS contract encodes du[13] = 0 only as a structural zero and not as a derived conservation, the projection may require an additional algebraic witness that is currently external.

## Minimal theorem signature (architecture only)
```
theorem first_12_explicit_time_adapter
  (σ : Time → State13)
  (h_du13 : ∀ t, σ' t 13 = 0)
  (c0 : ℝ)
  (ramp : Time → ℝ × ℝ := λ t, (c0 * t, c0))
  : ProjectedDynamics (π σ) ramp
```
All hypotheses remain external; no proof is claimed. Source binding, domain coverage, and flowpipe existence stay pending.

## Admission
`architecture_only`

This review does not promote any registry entry, does not alter StateStore, does not close P8, and does not assert flowpipe coverage or source binding. Integration remains subject to the normal harvest gates.

Forbidden boundaries respected: no identification of 13-state source with 14-state ramp ODE; no existence/coverage claim; no silent change to the target theorem; no source edits.
