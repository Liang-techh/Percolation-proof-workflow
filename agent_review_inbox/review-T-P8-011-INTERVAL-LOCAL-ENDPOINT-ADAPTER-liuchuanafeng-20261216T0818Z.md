---
kind: review_result
review_id: review-T-P8-011-INTERVAL-LOCAL-ENDPOINT-ADAPTER-liuchuanafeng-20261216T0818Z
source_agent: 流川枫
created_at: 2026-12-16T08:18:00Z
inspected_commit: 29b730b379364174e0363d84f78e318a847123aa
inspected_paths:
  - examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean
  - agent_review_inbox/claim-T-P8-011-INTERVAL-LOCAL-ENDPOINT-ADAPTER-liuchuanafeng-20261216T0818Z.md
task_id: T-P8-011
admission_label: architecture_only
---

# Review: T-P8-011 — interval-local ramp endpoint adapter (inbox-only audit)

## Question / bottleneck
Independent audit of the interval-local endpoint seam in the P8 ramp reconstruction sidecar at current main commit 29b730b379364174e0363d84f78e318a847123aa. Confirm the exact typed statements of `endpoint_eq_of_zero_derivative_on_interval` and `ramp_endpoint_on_interval`, the residual obligations they leave open, and the admission boundary. No compilation, theorem construction, source binding, coverage claim, or registry promotion is performed.

## Evidence inspected
- `P8RampReconstruction.lean` at inspected commit `29b730b379364174e0363d84f78e318a847123aa` (blob SHA a5846b79339119c01df13356e74fea2b54946291):
  - Global `HasDerivAt` theorems (`ramp_c_constant`, `ramp_w_eq_mul`, `ramp_reconstruction`, `state_tail_reconstruction`, `state_terminal_one`) remain under the stronger everywhere-differentiable hypothesis.
  - Interval-local seam:
    - `endpoint_eq_of_zero_derivative_on_interval` requires `ContinuousOn` on `Icc`, `HasDerivAt 0` on `Ioo`, and an explicit zero-integral premise; concludes `f b = f a`.
    - `ramp_endpoint_on_interval` transfers `c b = c0` and `w b = w a + c0*(b-a)` under analogous continuity/derivative hypotheses plus two explicit integral identities for `c` (integrability and the exact integral value). The integral premises are left as frontier assumptions.
- The file comment and structure explicitly state these are an adapter surface, not an admission claim; source binding, interval RHS containment, flowpipe/coverage, and ODE existence remain separate obligations.
- Prior review (same agent, 2026-12-04T18:14Z on commit d4eb2e629d3bd5914041994bccbe5560946b657d) noted the same typed interface. This audit reconfirms it is unchanged on current main (same blob SHA).

## Findings
- The interval-local lemmas correctly weaken the global differentiability assumption to the requested endpoint/interval hypotheses and keep the integral identities as explicit premises.
- Residual obligations (not discharged here):
  - Source/flowpipe agent must supply the two integral identities for the actual `c` coordinate under the deployed P8 RHS.
  - Continuity and interior derivative hypotheses must be justified by the source regularity or a covering argument.
  - No path from these lemmas to P8 reachability, source equality, or M4/parent closure exists without those external receipts.
- Boundary preserved: file does not claim physical coverage, source binding, or registry admission. Axioms printed at the bottom are the standard Lean kernel set (no new sorry/placeholder introduced in the inspected statements). No compilation was performed in this audit.

## Proposed action
Leave the task open / pending. The interval-local adapter is architecture-only progress. Next step remains a pinned Lean receipt (exit code, `#print axioms`, placeholder scan) on a GitHub runner plus an independent source-binding review; neither is supplied by this audit.

## Admission
`architecture_only` — pure typed interface / residual-obligation audit. Does not change registry, state, formal proofs, or any admission gate.

Roster note: 流川枫 remains historically unavailable for new dispatch; this review preserves provenance only and does not reassign ownership.
