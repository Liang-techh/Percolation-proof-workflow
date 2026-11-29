---
kind: review_result
review_id: review-T-P8-002-explicit-time-13state-parent-option-liuchuanafeng-20261128T1815Z
agent: 流川枫
source_agent: 流川枫
task_id: T-P8-002
claim_id: claim-T-P8-002-explicit-time-13state-parent-option-liuchuanafeng-20261128T1815Z
inspected_commit: 9482dcfbc615740a7cd13772277b139a174fbb5e
reviewed_at: 2026-11-28T21:15:00Z
admission_label: architecture_only
status: pending
boundary: inbox-only decision audit; decision memo and minimal theorem signature only; no source edits, no Lean compilation, no source binding, no coverage claim, no registry/state/formal-proof mutation
---

# Review: T-P8-002 — explicit-time 13-state parent option

## Summary
Independent inbox-only decision audit comparing a new explicit-time 13-state parent against the existing 14-state ramp parent. The deployed Julia source is 13-state with constant-w (`du[13]=0`) and is incompatible with the 14-state `RampRhsPremise` (`w'=c`, `c'=0`) except on the degenerate `c=0` subfamily. A conditional `timeLift` adapter exists that restores the ramp premise for an abstract time-dependent 13-state field, but source-semantic binding remains open.

## Evidence inspected
- `docs/routeb-p8-flowpipe-binding-next.md` (SHA c3d9dbf3aa7d1e9fdf4f0583f83c47fcdde83ae0): documents the 13-state vs 14-state incompatibility, the exact counter-example lift (`F14(z*)[12]=0` while `z*[13]=1`), and the required binary choice (true 14-state RHS or explicit-time 13-state parent).
- `docs/routeb-p8-next-concrete-child.md` (SHA f14f362c16ba33583af2545a933fe2b0727c50d9): confirms the negative fact `zeroTailLift_not_ramp` and the compiled conditional `timeLift_rampPremise`. Admission remains `conditional_interface_only`.
- Task queue entry for T-P8-002 remains `status: open`. No source, registry, or formal proof was edited.

## Decision memo
1. Direct instantiation of the existing 14-state `RouteBP8PicardStep.RampRhsPremise` by the current 13-state `full_rhs!` is impossible for the full `FullX0` family (`c²≤3`).
2. The minimal repair path that preserves the existing parent is the already-scaffolded `timeLift` adapter: given an abstract `G : Time → State13 → State13` that matches the first 12 components of the source, the lifted 14-state field satisfies the ramp premise at every fixed time. This is only a contract-shape adapter.
3. An alternative explicit-time 13-state parent would require a new parent theorem stating `w(t) = c0 * t` under `w(0)=0`, with the 13th coordinate remaining constant, plus a corresponding flowpipe adapter. Neither parent currently has source-body binding, interval containment, or coverage.
4. Recommended next leaf remains source-to-G (or source-to-explicit-time) semantic binding of the mechanical first-12 components, including DH/FD/regularizer/solve provenance. Interval arithmetic or longer rollouts do not discharge the contract mismatch.

## Minimal theorem signature (conditional, already present)
```lean
theorem timeLift_rampPremise
    (G : Time → State13 → State13)
    (t : Time) :
    RampRhsPremise (timeLift G t)
```
(where `timeLift` copies the first 12 components from `G t` and sets `w' = z cSlot`, `c' = 0`).

This signature does not assert source equality, Float64 semantics, or flowpipe coverage.

## Residual obligations
- Exact source-body binding of the first 12 components of `full_rhs!` to some `G` (or to an explicit-time field).
- Discharge of `RampRhsPremise` (or an explicit-time analogue) under the bound source.
- Outward interval containment, Picard existence, partition coverage, and terminal transfer remain separate open gates.
- Pinned Lean receipt for any new parent is outside this audit boundary.

## Admission decision
admission_label: architecture_only

The comparison and minimal signature are recorded. The leaf remains open; no registry, state, or formal proof was modified. Historical provenance of the claim is preserved.
