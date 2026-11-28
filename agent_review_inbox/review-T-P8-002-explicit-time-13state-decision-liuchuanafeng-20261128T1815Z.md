---
kind: review_result
review_id: review-T-P8-002-explicit-time-13state-decision-liuchuanafeng-20261128T1815Z
source_agent: 流川枫
created_at: 2026-11-28T18:15:00Z
inspected_commit: 9482dcfbc615740a7cd13772277b139a174fbb5e
inspected_paths:
  - docs/routeb-p8-flowpipe-binding-next.md
  - docs/routeb-p8-next-concrete-child.md
  - agent_review_inbox/task_queue.md
task_id: T-P8-002
admission_label: architecture_only
formal_certificate_allowed: false
registry_promoted: false
---

# Review result: T-P8-002 explicit-time 13-state parent option

## Question / bottleneck

Compare a new explicit-time 13-state parent with the existing 14-state ramp parent (`RouteBP8PicardStep`), including initial-domain and terminal statement changes. Deliver decision memo + minimal theorem signature. No source edits.

## Evidence

- `docs/routeb-p8-flowpipe-binding-next.md` (SHA of commit 9482dcfbc615740a7cd13772277b139a174fbb5e):
  - Current true-DH source (`full_rhs!`) is 13-state: reads `u[1:13]`, writes `du[13]=0`. No `c` state. Reachability problem `dim:13`.
  - Lean parent is 14-state (`Fin 14`: q1..q6, dq1..dq6, w, c) with `RampRhsPremise` requiring `F z wSlot = z cSlot` and `F z cSlot = 0` (i.e. `w'=c, c'=0`).
  - Natural lift of 13-state source to 14-state (setting both new derivatives to 0) contradicts the ramp premise on legal FullX0 points with `c
eq0` (e.g. mechanical energy 0, w=0, c=1). Only the degenerate `c=0` subfamily is compatible.
  - Explicit recommendation in the doc: either provide true 14-state RHS proving the ramp, or switch contract to explicit-time 13-state `F13(t)` with `w(t)=c*t` and corresponding parent/adapter.

- `docs/routeb-p8-next-concrete-child.md`:
  - Confirms the same incompatibility. Records `zeroTailLift_not_ramp` as a closed negative fact.
  - Provides a compiled conditional scaffold `timeLift G t` that lifts an abstract time-dependent 13-state field to a 14-state field satisfying the ramp premise for each fixed t.
  - Admission remains `conditional_interface_only`; does not bind real Julia source, Float64/FD/solve semantics, intervals, existence, or coverage.

No commands were re-run (read-only audit). No source/state/registry files were modified.

## Decision memo

**Prefer the explicit-time 13-state parent option as the next coherent contract.**

Rationale:
1. The deployed/probed Julia RHS is factually 13-state with constant-w (`du[13]=0`). Forcing a 14-state ramp (`w'=c, c'=0`) requires either changing the source semantics or restricting to the degenerate `c=0` family, both of which alter the intended perturbation class (`c^{2}≤3`).
2. The explicit-time lift (`w(t) = c * t`, `c` constant parameter, not state) matches the current source exactly for the first 12 components and the constant-w behavior, while still allowing a ramp-like growth of `w` if desired via the time parameter.
3. The existing 14-state parent and `RampRhsPremise` can be retained as an abstract target; the timeLift adapter already shows how to connect a 13-state time-dependent field to it without silently rewriting the parent statement.
4. Initial-domain: FullX0 remains on the 12 mechanical coordinates + bounds on the constant `c`. Terminal statements need only the time-dependent adapter; no change to the parent theorem body is required for the interface.
5. This choice keeps all source-binding, interval, existence, and coverage obligations explicitly open and fail-closed.

Alternative (true 14-state RHS) is possible but higher cost: it requires modifying or re-deriving the Julia `full_rhs!` to consume and evolve `c`, then re-proving the entire downstream chain. The docs already flag this as the other option; the 13-state path is the smaller semantic change relative to current source.

## Minimal theorem signature (interface only)

```lean
-- Abstract time-dependent 13-state field
variable (G : ℝ → State13 → State13)

-- Time-lift to 14-state that satisfies the existing RampRhsPremise at every fixed t
def timeLift (G : ℝ → State13 → State13) (t : ℝ) : State14 → State14 :=
  fun z => -- first 12 components from G t (project z), w' = z cSlot, c' = 0

theorem timeLift_rampPremise (G : ℝ → State13 → State13) (t : ℝ) :
    RampRhsPremise (timeLift G t) := by
  -- already present as compiled conditional in the scaffold
  sorry -- placeholder; existing proof is source-independent

-- Decision statement (non-executable)
-- The explicit-time 13-state parent is the recommended next contract
-- matching current 13-state source semantics; 14-state ramp remains the abstract target.
```

(The signature is illustrative; the actual compiled scaffold already exists and is referenced above. No new Lean was written or compiled in this review.)

## Admission

- admission_label: `architecture_only`
- This is a decision/audit result only. It does not constitute source binding, flowpipe coverage, Lean verification of a physical theorem, or registry evidence.
- formal_certificate_allowed remains false.
- No changes to state, registry, or formal proofs.
- Forbidden boundaries respected: no silent theorem change, no flowpipe claim.

## Requested action

Coordinator may harvest this as architecture_only / pending provenance. Next concrete child remains exact source-to-G semantic binding for the first 12 components (or a true 14-state RHS if that route is chosen later). Do not promote.
