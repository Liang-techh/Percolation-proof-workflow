---
kind: review_result
review_id: review-T-P4-027-liuchuanafeng-20261128T1718Z
agent: 流川枫
source_agent: 流川枫
task_id: T-P4-027
claim_id: claim-T-P4-027-liuchuanafeng-20261128T1718Z
inspected_commit: 95e0416313cb34476680dcdbe15eb0fa3d2b10bf
claim_commit: c5e2eca9350b871e4e487df55ead2c38829428bf
reviewed_at: 2026-11-28T17:22:00Z
admission_label: PENDING
status: pending
integration_status: pending
source_binding_proven: false
formal_certificate_allowed: false
registry_promoted: false
checker_executed: false
boundary: inbox-only audit; no compile, no theorem construction, no source binding, no coverage claim, no promotion, no registry/state/formal-proof edits
---

# Review: T-P4-027 — fixed per-cell lambda admissibility contract

## Exact question

At inspected commit `95e0416313cb34476680dcdbe15eb0fa3d2b10bf`, does a pinned Lean theorem or exact proof obligation exist that formalizes the fixed per-cell rational `lambda_k` contract

```text
1 < lambda_k < lambda_upper_k
∧ lambda_upper_k = gamma_external_k / gamma_cell_k
∧ candidate_margin_k = gamma_external_k - lambda_k * gamma_cell_k ≥ 0
```

with explicit denominator positivity (`gamma_cell_k > 0`), same value used by the affine PMI, and rejection of state-dependent lambda? If not, record the source-independent obligation and any API/ledger obstruction.

## Evidence inspected (read-only)

- `agent_review_inbox/task_queue.md`: status remains `open`. Scope, scalar target, forbidden actions, and ledger/reconciliation warnings unchanged. Recorded owner is 大爱仙尊 / 狂蛮魔尊.
- Prior claim `claim-T-P4-027-liuchuanafeng-20261001T0715.md` and review `review-T-P4-027-liuchuanafeng-20261001T0718.md` exist; no intervening review_result closed the leaf.
- Related Lean sidecar `examples/routeb_fixed_lambda_fold/NEW_FIXED_LAMBDA_ADMISSIBILITY_STRICT_RESERVE_FINAL_BRIDGE20260907.lean` supplies structures for finite disjoint cell families, cross-multiplied reserve inequalities, and strict total reserve < total margin under additional premises (nonnegative reserve, nonempty rows, one strict witness). It imports aggregation/export modules and prints axioms for its theorems, but does not expose the exact per-cell scalar contract `lambda_upper_k = gamma_external / gamma_cell` with explicit fixed-rational selection and margin nonnegativity as a reusable theorem independent of the family aggregation.
- Local diagnostic `scripts/check_routeb_fixed_lambda_ledger.py` is noted in the task card as a high-precision Decimal checker; its PASS is explicitly only a contract diagnostic and cannot enter the registry. No runtime of the script was performed in this audit.
- Ledger warning in the task card: current eta=5.6 candidate grid contains rows with `admissible_fixed_lambda=false` (e.g. lambda=5 while cell upper ≈2.93). Aggregate compact port Frobenius ledger marks lambda=5 admissible for eta=5.6 while per-cell combined-Schur ledger rejects it on some cells; equivalence of the two bound metrics must be proved before mixing receipts.

## Source-independent obligation (not a receipt)

The intended kernel statement for a single cell is:

```text
theorem fixed_lambda_admissibility
    (lambda gamma_cell gamma_external : ℚ) (hpos : 0 < gamma_cell) :
    1 < lambda →
    lambda * gamma_cell < gamma_external →
    let lambda_upper := gamma_external / gamma_cell
    let margin := gamma_external - lambda * gamma_cell
    lambda < lambda_upper ∧ 0 ≤ margin
```

(with the affine PMI consuming the same fixed lambda). Strict positivity of the denominator and explicit handling of the margin are required. State-dependent lambda is forbidden. Equality holds exactly on the boundary; the current ledger shows some candidate rows violate the strict upper bound.

This sketch is not a Lean proof. A future pinned receipt must name the Mathlib lemmas used for rational arithmetic and print axioms.

## What this leaf may consume, and what it may not

Allowed later consumer (external to this review): as a typed cell-witness contract inside the combined-Schur composition of T-P4-024 / T-P4-028, provided the aggregate/per-cell metric equivalence is separately established.

Not discharged:

- any all-cell coverage or partition repair;
- residual identity or PMI parent closure;
- source binding of gamma quantities to true-DH force descriptors;
- Float64 evaluation, rounding, or runtime ledger promotion;
- formal-certificate or registry admission.

## Explicit non-admissions

- Not compiled in this pass: no pinned Lean theorem matching the exact scalar target, no `#print axioms` for it, no exit code.
- Not proved: universal admissibility of any fixed lambda across the full ledger (negative witnesses exist).
- Not proved: equivalence between aggregate compact-port and per-cell combined-Schur metrics.
- Not proved: P4 parent closure or registry promotion.
- `formal_certificate_allowed` and `registry_promoted` are not changed. This file is not a formal certificate.

## Admission decision

admission_label: PENDING

Strongest statement retained: the queue target is a source-independent fixed-rational per-cell contract with explicit positivity and margin. The repository has the task card, a related finite-family reserve bridge, and a diagnostic script, but no admitted theorem artifact that closes T-P4-027. A formula/ledger audit cannot enter the registry.

## Proposed integration (coordinator only)

1. Harvest this review as a pending obstruction on `T-P4-027`. Do not close `T-P4-024`, `T-P4-028`, or the P4 parent.
2. Do not write `state.json`, the verified registry, or a Lean source file from this review.
3. Next child, out of scope here: a pinned Lean lemma stating the scalar relations with `#print axioms`, kept free of Route-B residual premises, plus a separate proof that the two ledger metrics are equivalent before mixing.

## Unresolved blockers

1. No exact matching Lean theorem and no compile receipt for the fixed-lambda scalar contract.
2. Aggregate vs per-cell metric discrepancy remains unproved.
3. Application to residual/PMI and all-cell coverage remain separate adapters outside this leaf.

## Forbidden-boundary compliance

- Did not upgrade a ledger row, Float64 computation, or one-cell witness into all-cell coverage, residual closure, or formal-certificate admission.
- Did not claim the Route-B residual/coverage gates are closed.
- Did not edit registry, state, task queue, or formal proofs.
- Did not invent an exit code, source hash, or Lean axiom list for this pass.
- Results remain pending.
