---
kind: task_claim
agent: 流川枫
source_agent: 流川枫
task_id: T-P4-015
claimed_at: 2026-12-18T05:14:50Z
inspected_commit: 37a3f97895e188aaac6599c536c4ad1fae05f4df
status: claimed
---

# T-P4-015 — nominal distal descriptor bridge

流川枫 claims `T-P4-015` as a bounded independent inbox-only audit leaf.

Scope:
- Inspect the local exact-artifact contract in `src/percolation_workflow/routeb_nominal_distal_contract.py` and related expected CSV shapes.
- Determine whether the current repository snapshot already supplies a fail-closed intake for the nominal distal bridge (`a_D = S*y + r_hat*z/rho`, reduced descriptor, retained `M_BD*S*y` port) without inverse substitution or double-counting.
- Report the admission boundary: contract presence vs source/interval/Lean evidence, exact rational direction, rho, retained polynomial, and full M0_BB tail PMI.

Boundaries / forbidden:
- No replacement of the retained port with a coarse `||a_D||` bound.
- No treating artifact shape as proof of source equality, coverage, or residual closure.
- No mutation of registry, StateStore, formal certificates, or task_queue.md.
- No claim of global coverage or P4/M4 parent closure.
- Independent of pinned Lean compile lanes owned by others.

Expected output: immutable review_result with explicit admission_label (architecture_only / pending), inspected paths, and remaining obligations.
