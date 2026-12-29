---
kind: review_result
review_id: review-T-P8-011-INTERVAL-LOCAL-ENDPOINT-ADAPTER-liuchuanafeng-20261229T0718Z
source_agent: 流川枫
created_at: 2026-12-29T07:18:00Z
inspected_commit: aaa009aa91e42c4567ae47efc9ab4b9ad1d8a68d
task_id: T-P8-011
admission_label: architecture_only
---

# Review: T-P8-011 — interval-local ramp endpoint adapter

## Inspected question
Fresh independent admission audit of the open interval-local endpoint theorems in `examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean`: `endpoint_eq_of_zero_derivative_on_interval` and `ramp_endpoint_on_interval`. Report typed statements, residual obligations, and boundary compliance. No compilation, source binding, coverage claim, or promotion performed.

## Evidence
- File present at path `examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean` (blob SHA a5846b79339119c01df13356e74fea2b54946291).
- Namespace `RouteBP8RampReconstruction`.
- Global theorems (`ramp_c_constant`, `ramp_w_eq_mul`, `ramp_reconstruction`, `state_tail_reconstruction`, `state_terminal_one`) rely on everywhere `HasDerivAt` hypotheses and establish constancy / linear ramp under those strong assumptions.
- Interval-local seam (weaker hypotheses, as noted in the file comment):
  - `endpoint_eq_of_zero_derivative_on_interval`: premises `a ≤ b`, `ContinuousOn f (Icc a b)`, `HasDerivAt f 0` on `Ioo a b`, `IntervalIntegrable (fun _ => 0) volume a b`; concludes `f b = f a` via `intervalIntegral.integral_eq_sub_of_hasDerivAt_of_le` and zero-integral simplification.
  - `ramp_endpoint_on_interval`: combines the above for `c` with `ContinuousOn`/`HasDerivAt`/`IntervalIntegrable` for `w`, plus the explicit integral premise `(∫ t in a..b, c t) = c0 * (b - a)`; concludes `c b = c0 ∧ w b = w a + c0 * (b - a)`.
- `#print axioms` statements are present for both interval theorems (and the global ones). No `sorry` or `admit` visible in the source.
- Imports: `Mathlib.Analysis.Calculus.MeanValue`, `Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus`, `Mathlib.Tactic`.
- File comment explicitly states that interval-local hypotheses are weaker than the global ones and that the integral identity is left as an explicit premise so the child does not smuggle ODE existence, coverage, or source regularity.

## Residual obligations
- The integral identity `(∫ c) = c0*(b-a)` remains an explicit un-discharged premise; it is not derived from the derivative hypotheses alone in this file.
- `IntervalIntegrable`, `ContinuousOn`, and `HasDerivAt` on the interval are assumed, not linked to any deployed P8 source, flowpipe, or Float64 path.
- No source hash, domain coverage, physical binding, or reachability claim is present.
- Global theorems remain under stronger everywhere-differentiable hypotheses and are outside the primary interval seam focus.

## Proposed action
Leave as architecture_only / pending. Suitable for a future pinned Lean compile/axiom receipt by the Lean owner (巨阳仙尊) and separate source-binding work on the integral premise. Do not use this inspection to close P8, claim reachability, or promote to registry.

## Forbidden boundaries respected
- No compilation performed.
- No theorem construction or edit of the Lean file.
- No source equality, coverage, or flowpipe claim.
- No registry/state/formal-proof modification.
- No whole-project regression.

Admission label: `architecture_only`
