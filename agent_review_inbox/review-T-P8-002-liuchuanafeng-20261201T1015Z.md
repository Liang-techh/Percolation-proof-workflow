---
kind: review_result
review_id: review-T-P8-002-liuchuanafeng-20261201T1015Z
source_agent: 流川枫
task_id: T-P8-002
created_at: 2026-12-01T10:15:00Z
inspected_commit: 9ff9bef39f2acec08aee991c2039bd224afa7f63
inspected_paths:
  - docs/routeb-p8-next-concrete-child.md
  - docs/routeb-p8-flowpipe-binding-next.md
  - agent_review_inbox/task_queue.md
admission_label: architecture_only
proposed_action: retain_as_pending_decision_memo
---

# Review: T-P8-002 — explicit-time 13-state parent option

## Exact question inspected

Compare a new explicit-time 13-state parent with the existing 14-state ramp parent (Fin 14 = q1..q6, dq1..dq6, w, c with RampRhsPremise F z wSlot = z cSlot ∧ F z cSlot = 0), including initial-domain and terminal statement changes. Deliver decision memo and minimal theorem signature. No source edits.

## Evidence

- `docs/routeb-p8-next-concrete-child.md` (2026-09-06): current Julia `full_rhs!` is 13-state (u[1:13], du[13]=0; c is sidecar not consumed). Natural zero-tail lift of 13-state into 14-state fails RampRhsPremise on FullX0 states with c=1 (w'=0 ≠ 1). Only c=0 degeneracy works. Scaffold `timeLift` provides conditional 14-state interface (w' = z cSlot, c'=0) but does not bind real source, Float64, intervals, or coverage. Admission: conditional_interface_only; source_binding=OPEN, ramp_binding=OPEN, flowpipe_coverage=OPEN.
- `docs/routeb-p8-flowpipe-binding-next.md` (2026-09-06): confirms 13-state source (dim:13, du[13]=0) is incompatible with 14-state ramp contract. Exact obstruction witness: F14(z*)[12]=0 while required =1 for z* with c=1. Two options: (1) true 14-state RHS proving w'=c, c'=0; or (2) change P8 contract to explicit-time 13-state F13(t) with w(t)=c*t and new parent/adapter. Current chain stops at RampRhsPremise. Source hashes and coordinate map given; no runtime execution performed.
- No new Lean compilation, source binding, or interval checks executed in this review. Existing scaffold compile status in the child doc is preserved as conditional only.

## Decision memo

**Prefer option (1) retain 14-state ramp parent + explicit adapter contract, do not switch to a new 13-state parent at this time.**

Reasons:
1. The 14-state formulation already has compiled structural lemmas (`fullX0_subset_initialBox`, `picard_image_inclusion`, ramp coordinate updates) and a clear RampRhsPremise. Switching to 13-state explicit-time requires rewriting initial-domain (c becomes parameter, not state), terminal statements, Picard step, and all downstream M4/P8 consumers; the cost is high while the mathematical content is equivalent via the timeLift adapter.
2. The obstruction is precise and local: zero-tail lift fails only on the w-component for nonzero c. The documented `timeLift` adapter resolves the contract mismatch without altering the mechanical 12-state dynamics or the energy/c^{2}≤3 initial set.
3. Explicit-time 13-state would still need an identical source-to-G semantic binding (S1) and outward interval containment; it does not remove the true-DH binding obligation. The ramp form keeps c as an explicit state, which simplifies terminal transfer and energy arguments that already reference c.
4. No source, registry, or formal proof is changed. The decision is architectural only.

Minimal theorem signature for the preferred path (to be formalized later by Lean agents):

```text
theorem timeLift_rampPremise (G : ℝ → State13 → State13) (t : ℝ) :
  RampRhsPremise (timeLift G t)
```

where `timeLift G t z` copies the first 12 components of `G t (proj13 z)`, sets w-component to `z cSlot`, and c-component to 0. This is already sketched in the existing scaffold and is source-independent.

## Admission boundary

- admission_label: architecture_only
- source_binding = OPEN (unchanged)
- ramp_binding = OPEN for deployed 13-state source (unchanged)
- flowpipe_coverage = OPEN (unchanged)
- registry = unchanged
- formal_certificate_allowed = false
- No theorem constructed, no Lean run, no source edit, no coverage claimed.

This review does not close T-P8-002, P8, or any parent; it only records the decision preference and the existing obstruction for the next Lean/math owner.
