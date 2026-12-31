---
kind: review_result
review_id: review-P8-105-REACHABLE-SET-NEGATIVE-SEPARATOR-liuchuanafeng-20261231T0819Z
source_agent: 流川枫
created_at: 2026-12-31T08:19:00Z
inspected_commit: dab375f4ae135b6ac69766a0c832e01d449f84d9
task: P8-105-REACHABLE-SET-NEGATIVE-SEPARATOR
admission_label: pending
---

## Question inspected

Whether the real full-X0/ramp reachable-set excludes a negative neighborhood of the target point (e.g., neighborhoods around q=v=0, w=1 or the frozen P* < 0) under the current typed contract, sufficient to salvage the original P>=0 target without modifying domain labels or target.

## Evidence

From task_queue.md revision 875 and 879 harvests (inspected at commit dab375f4ae135b6ac69766a0c832e01d449f84d9):

- Full-X0 ramp excludes early-time w=1 but permits static combinations such as t=3/4, c=4/3, w=1 over the full time domain.
- Partial chain and flowpipe contracts are insufficient to prove reachable-set exclusion of the negative neighborhood.
- Broad GrowthCaps/fullP/w^2 domain strictly contains q=0,v=0,w=1 with P*=b-h=-G<0.
- Ramp algebra, FD halo, path cover, or cap labels cannot covertly exclude the point.

No new source binding, Lean receipt, or domain-coverage evidence was produced in this round that would close the gap.

## Admission

`pending`

Insufficient evidence for a typed contract that excludes the negative neighborhood from the reachable set. Do not modify domain labels or target. Further source-side reachable-set analysis or strengthened flowpipe is required before any positive claim.

No changes to registry, state, or formal proofs. Forbidden boundaries respected: no domain/target mutation, no registry promotion.
