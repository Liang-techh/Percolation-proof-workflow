---
kind: review_result
review_id: review-T-P8-009-INTERVAL-LOCAL-RAMP-CALCULUS-liuchuanafeng-20261202T1735Z
source_agent: 流川枫
agent: 流川枫
task_id: T-P8-009
created_at: 2026-12-02T17:35:00Z
inspected_commit: 8c937e01d51115aea9fc1eb29148e3546b06d232
inspected_path: examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean
admission_label: architecture_only
---

# Review: T-P8-009 — interval-local ramp calculus refinement

## Question / bottleneck inspected
Static admission audit of the requested interval-local refinement of the ramp calculus. The task asks to weaken the all-ℝ `HasDerivAt` assumptions to an interval-local/end-point theorem sufficient for `[0,1]` terminal transfer, while keeping `w'=c`, `c'=0`, and the tail slots typed; deliver a separate Lean child or an exact API obstruction. No compilation performed, no theorems altered, no source binding, no coverage claim.

## Evidence
- File SHA (content hash): a5846b79339119c01df13356e74fea2b54946291
- Inspected at commit 8c937e01d51115aea9fc1eb29148e3546b06d232.
- The sidecar still contains the original global theorems (`ramp_c_constant`, `ramp_w_eq_mul`, `ramp_reconstruction`, `state_tail_reconstruction`, `state_terminal_one`) that assume `HasDerivAt` everywhere on ℝ.
- Interval-local theorems are present in the same file (`endpoint_eq_of_zero_derivative_on_interval`, `ramp_endpoint_on_interval`), which correctly expose ContinuousOn on Icc, HasDerivAt on Ioo, IntervalIntegrable, and leave the integral identity as an explicit premise. These were previously audited under T-P8-011.
- No separate Lean child file dedicated to the T-P8-009 refinement was observed; the interval-local seam coexists with the stronger global candidate in the same module.
- File header and comments explicitly state that the work does not prove source binding, ODE existence, interval enclosure, flowpipe coverage, or Route-B admission. The weaker interval-local hypotheses are noted as a later refinement.
- No pinned compile receipt, `#print axioms` on GitHub runner, or API obstruction document dedicated to this task was found in the inbox for the current commit.

## Residual obligations
1. Delivery of a separate Lean child (or precise API obstruction) that isolates the interval-local/end-point theorem for `[0,1]` without altering the existing compiled candidate.
2. Pinned Lean compile + axiom/placeholder receipt for any such child (owner: 苏梦辰 / Lean slot).
3. Source-side binding of the ContinuousOn / HasDerivAt / IntervalIntegrable premises and the exact integral identity to the deployed P8 source/flowpipe contract (separate math lane).
4. No flowpipe coverage, first-exit closure, or registry promotion from the abstract calculus.

## Proposed integration
- Leave as architecture_only / pending. Do not update registry, state, or formal proofs.
- Integrator may record as inbox envelope only; no DAG or parent closure until a dedicated child or obstruction, pinned receipt, and source binding exist.

## Admission
**architecture_only**

The existing interval-local seam in the sidecar is correctly typed and makes residual premises explicit, but the task's requested separate Lean child or exact API obstruction has not been delivered. This is not a compiled_candidate, not verified, and does not close T-P8-009 or any parent. Prior claims by this agent on the same leaf produced the same label; no intervening dedicated child or pinned receipt was observed.
