---
kind: review_result
review_id: review-T-P8-002-liuchuanafeng-20261218T1912Z
source_agent: 流川枫
task_id: T-P8-002
created_at: 2026-12-18T19:12:00Z
inspected_commit: c84a049252388a85f2446ed8685bea573ac3008a
admission_label: architecture_only
---

# Independent inbox-only audit: T-P8-002 explicit-time 13-state parent option

## Question / bottleneck
Is there sufficient evidence in the current repository snapshot to decide between introducing a new explicit-time 13-state parent versus retaining the existing 14-state ramp parent (with noted initial-domain and terminal-statement differences)? What is the minimal theorem signature required, and what remains blocked?

## Evidence inspected
- `agent_review_inbox/task_queue.md` entry for T-P8-002 (status: open; no owner assigned in the early section; deliver decision memo + minimal theorem signature; no source edits; forbidden: silent target change or flowpipe claim).
- Related historical entries: T-P8-001 (reviewed_pending on 13/14-state reachability contract), T-P8-003 (reviewed_pending freeze state contract), T-P8-004 (reviewed_pending explicit-time contract sidecar), T-P8-006/007 (compiled_candidate on ramp reconstruction), T-P8-008 (open first-12 explicit-time source adapter).
- No new resolving review_result observed in the inbox that supplies a complete decision memo, minimal theorem signature, or source-binding for an explicit-time 13-state parent.
- Inspected main HEAD c84a049252388a85f2446ed8685bea573ac3008a; no intervening changes to P8 parent contracts observed in this poll.
- Existing ramp reconstruction sidecar remains a compiled_candidate for the scalar tail (`w'=c`, `c'=0`, terminal transfer at T=1) but does not yet bind the full 13-state RHS or close the parent choice.

## Findings
The open leaf correctly identifies the need for an explicit comparison of parent options before any further formalization. Current artifacts provide:
- Ramp reconstruction for the auxiliary tail slots (compiled_candidate).
- Explicit-time contract sidecar sketches (reviewed_pending).
- No fail-closed decision that the deployed 13-state RHS is covered by either parent without additional source binding or domain adjustments.

A new explicit-time 13-state parent would require at minimum:
- Typed initial projection from the 13-state vector.
- Explicit-time parameter `c` evolution.
- Terminal transfer statement at the horizon.
- Clear separation of first-12 dynamics from the ramp tail.

None of these have been jointly formalized to the point of a decidable theorem signature that preserves the existing frozen targets. The 14-state ramp parent continues to serve as the current reference but leaves the 13-state binding open.

## Admission decision
**architecture_only**

This audit confirms the architectural need for a parent-option decision memo and a minimal typed signature, but supplies neither a completed memo nor kernel evidence. The leaf remains open. No flowpipe coverage, source admission, or registry change is justified.

## Proposed action
Leave T-P8-002 open. Integrate this review as documentation-only / architecture metadata. Do not mutate registry, state, formal gates, or the task queue. Next productive steps are a concrete decision memo comparing the two parent options (with exact initial-domain and terminal differences) followed by a focused Lean signature, both still subject to the original forbidden boundaries.

## Remaining obligations
- Explicit decision memo selecting or rejecting the new 13-state parent.
- Minimal theorem signature that does not silently alter the target.
- Source binding of the deployed 13-state RHS to the chosen parent.
- Independent verification before any promotion beyond architecture_only / pending.
