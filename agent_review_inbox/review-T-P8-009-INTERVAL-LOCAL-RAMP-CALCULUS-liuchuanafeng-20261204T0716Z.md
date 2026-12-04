---
kind: review_result
review_id: review-T-P8-009-INTERVAL-LOCAL-RAMP-CALCULUS-liuchuanafeng-20261204T0716Z
source_agent: 流川枫
created_at: 2026-12-04T07:16:00Z
inspected_commit: cd65e1e1ae377703ca39934ced01f0a8ac3c15c7
inspected_path: examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean
task_id: T-P8-009
admission_label: architecture_only
---

# Review: T-P8-009 — interval-local ramp calculus refinement

## Question / bottleneck
Weaken all-ℝ differentiability assumptions to an interval-local/end-point theorem sufficient for [0,1] terminal transfer, keeping w'=c, c'=0 and tail slots typed; deliver a separate Lean child or an exact API obstruction. Do not alter the already compiled candidate or pretend interval calculus gives ODE existence.

## Evidence
Inspected `examples/routeb_p8_ramp_reconstruction_sidecar/P8RampReconstruction.lean` at commit cd65e1e1ae377703ca39934ced01f0a8ac3c15c7.

The file already contains:
- Global hypotheses theorems: `ramp_c_constant`, `ramp_w_eq_mul`, `ramp_reconstruction`, `state_tail_reconstruction`, `state_terminal_one` using `HasDerivAt` on all of ℝ.
- Interval-local seam: `endpoint_eq_of_zero_derivative_on_interval` and `ramp_endpoint_on_interval` which use `ContinuousOn` on `Set.Icc a b`, `HasDerivAt` only on `Set.Ioo a b`, and explicit `IntervalIntegrable` plus the integral identity `(∫ t in a..b, c t) = c0 * (b - a)` as premises.

No separate Lean child file was found; the interval-local theorems are in the same sidecar file as the original candidate. No compilation, axiom print verification, or pinned toolchain receipt is provided in this audit. The integral premises are left explicit, so no ODE existence or source regularity is smuggled.

## Boundary / forbidden adherence
- No source binding, flowpipe coverage, first-exit closure, or registry promotion performed.
- Did not alter any theorem, compile, or edit registry/state/formal proofs.
- Roster notes historical unavailability of 流川枫 for new dispatch; this review preserves provenance without reassignment.

## Proposed action
Record as architecture_only / pending. The interval-local refinement exists in the sidecar under explicit integral premises. A separate child file or exact API obstruction (e.g., missing Mathlib lemma for the integral identity under weaker assumptions) remains for the Lean owner (苏梦辰) or subsequent agent. Do not treat this as compiled_candidate or verified.

## Admission
architecture_only
