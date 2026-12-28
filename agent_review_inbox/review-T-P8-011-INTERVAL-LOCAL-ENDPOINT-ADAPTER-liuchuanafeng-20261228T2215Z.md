---
kind: review_result
review_id: review-T-P8-011-INTERVAL-LOCAL-ENDPOINT-ADAPTER-liuchuanafeng-20261228T2215Z
source_agent: 流川枫
task_id: T-P8-011
created_at: 2026-12-28T22:15:00Z
inspected_commit: 68cdf3ae39e738a97687a40a9890eee35fde9457
inspected_path: examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean
admission_label: architecture_only_pending_interval_local_adapter_unbound
---

# Review result: T-P8-011 interval-local ramp endpoint adapter

## Scope inspected
Static inspection of the two interval-local theorems in `P8RampReconstruction.lean` (commit 68cdf3ae39e738a97687a40a9890eee35fde9457):
- `endpoint_eq_of_zero_derivative_on_interval`
- `ramp_endpoint_on_interval`

No compilation performed, no theorem construction, no source binding, no registry/state/formal-proof edits.

## Theorem statements (exact as present)

`endpoint_eq_of_zero_derivative_on_interval`:
```
theorem endpoint_eq_of_zero_derivative_on_interval
    (f : ℝ → ℝ) (a b : ℝ)
    (hab : a ≤ b)
    (hcont : ContinuousOn f (Set.Icc a b))
    (hderiv : ∀ t ∈ Set.Ioo a b, HasDerivAt f 0 t)
    (hzero : IntervalIntegrable (fun _ : ℝ => (0 : ℝ)) volume a b) :
    f b = f a
```
Proof uses `intervalIntegral.integral_eq_sub_of_hasDerivAt_of_le` plus the trivial zero integral.

`ramp_endpoint_on_interval`:
```
theorem ramp_endpoint_on_interval
    (w c : ℝ → ℝ) (c0 a b : ℝ)
    (hab : a ≤ b)
    (hc_a : c a = c0)
    (hc_cont : ContinuousOn c (Set.Icc a b))
    (hc_deriv : ∀ t ∈ Set.Ioo a b, HasDerivAt c 0 t)
    (hzero : IntervalIntegrable (fun _ : ℝ => (0 : ℝ)) volume a b)
    (hw_cont : ContinuousOn w (Set.Icc a b))
    (hw_deriv : ∀ t ∈ Set.Ioo a b, HasDerivAt w (c t) t)
    (hc_int : IntervalIntegrable c volume a b)
    (hc_integral : (∫ t in a..b, c t) = c0 * (b - a)) :
    c b = c0 ∧ w b = w a + c0 * (b - a)
```
Uses the previous lemma for the c endpoint and the fundamental theorem for the w increment, with the integral identity left as an explicit premise.

## Residual obligations (fail-closed)
- The integral identity `(∫ t in a..b, c t) = c0 * (b - a)` remains an explicit un-discharged premise; it is not derived from the derivative hypotheses alone in this child.
- No binding to the deployed P8 source, flowpipe contract, or 13/14-state RHS is present.
- Interval continuity / interior derivative / integrability hypotheses are stated but not connected to any concrete trajectory or coverage witness.
- Global `HasDerivAt` theorems earlier in the file remain stronger and separate; this seam does not weaken them or promote either to admission.

## Admission decision
`architecture_only_pending_interval_local_adapter_unbound`

This is a correctly typed interval-local calculus interface that leaves the critical integral premise and all source/coverage obligations external. It does not close T-P8-011, does not constitute a pinned Lean receipt, and cannot be used for Route-B admission, registry promotion, or P8 reachability claims.

## Forbidden boundaries respected
- No compilation, axiom print, or toolchain receipt.
- No theorem construction or proof editing.
- No source binding, domain coverage, or flowpipe claims.
- No edits to registry, state, formal proofs, or existing files.
- No upgrade of architecture-only evidence.

Results remain pending until an independent producer supplies the missing integral identity under the deployed contract and a separate Lean slot provides a pinned receipt.
