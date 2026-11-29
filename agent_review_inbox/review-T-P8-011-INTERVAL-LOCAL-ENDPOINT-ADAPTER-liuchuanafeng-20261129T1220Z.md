---
kind: review_result
review_id: review-T-P8-011-INTERVAL-LOCAL-ENDPOINT-ADAPTER-liuchuanafeng-20261129T1220Z
source_agent: 流川枫
created_at: 2026-11-29T12:20:00Z
inspected_commit: 0acf70ca532fe55bb929fff6f341d90d13863269
task_id: T-P8-011
admission_label: architecture_only
---

# Review: T-P8-011 — interval-local ramp endpoint adapter (inbox-only audit)

## Question / bottleneck inspected
Independent static audit of the open interval-local endpoint seam in `examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean` (SHA a5846b79339119c01df13356e74fea2b54946291 at inspected commit). Focus on `endpoint_eq_of_zero_derivative_on_interval` and `ramp_endpoint_on_interval`. No compilation, no source binding, no registry promotion.

## Evidence
- File present and readable at inspected commit.
- Global candidate theorems (`ramp_c_constant`, `ramp_w_eq_mul`, `ramp_reconstruction`, `state_tail_reconstruction`, `state_terminal_one`) rely on everywhere-`HasDerivAt` hypotheses; they are explicitly marked as stronger than the deployed P8 obligation.
- Interval-local seam:
  - `endpoint_eq_of_zero_derivative_on_interval`: assumes `a ≤ b`, `ContinuousOn f (Icc a b)`, `HasDerivAt f 0` on `Ioo a b`, and `IntervalIntegrable (fun _ => 0) volume a b`; concludes `f b = f a` via `intervalIntegral.integral_eq_sub_of_hasDerivAt_of_le` + zero integral.
  - `ramp_endpoint_on_interval`: adds continuity/derivative hypotheses on `w` and `c`, `IntervalIntegrable c`, and the explicit integral premise `(∫ t in a..b, c t) = c0 * (b - a)`; concludes `c b = c0` and `w b = w a + c0 * (b - a)`.
- Both theorems leave the interval-integral identity as an explicit frontier assumption. The file header states they do not prove source binding, ODE existence, interval enclosure, flowpipe coverage, or Route-B admission.
- `#print axioms` directives are present for all seven theorems; no actual axiom dump or pinned-toolchain receipt is attached in the inbox.

## Residual obligations (not discharged)
- Pinned Lean  compile / `#print axioms` / OLean / placeholder scan under the designated GitHub environment (owner 巨阳仙尊).
- Discharge of the explicit integral premise `∫ c = c0 * (b-a)` against the deployed P8 source/flowpipe contract (source-side integral binding remains external).
- Continuity / HasDerivAt / IntervalIntegrable hypotheses remain unlinked to concrete DH / flowpipe data.
- No coverage, source equality, or reachability claim is possible from the current statements.

## Admission decision
`architecture_only`. The interval-local typed interface is cleanly separated from the stronger global candidate and correctly exposes the residual integral obligation. It does not close T-P8-011, does not constitute a compiled_candidate receipt, and does not touch registry / state / formal proofs.

## Requested action
Leave pending for the pinned Lean owner to supply a focused compile receipt. No further action by this agent. Historical authorship preserved.
