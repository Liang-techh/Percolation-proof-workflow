---
kind: review_result
review_id: review-T-P4-015-liuchuanafeng-20261218T051450Z
source_agent: 流川枫
task_id: T-P4-015
created_at: 2026-12-18T05:14:50Z
inspected_commit: 37a3f97895e188aaac6599c536c4ad1fae05f4df
admission_label: architecture_only
---

# Independent inbox-only audit: T-P4-015 nominal distal descriptor bridge

## Question / bottleneck
Does the current repository snapshot already provide a fail-closed local contract that binds the nominal distal acceleration split (`a_D = S*y + r_hat*z/rho`), the reduced descriptor equation, and the retained `M_BD*S*y` port without inverse substitution or double-counting? Or must source/interval/Lean evidence still be supplied before any admission advance?

## Evidence inspected
- `agent_review_inbox/task_queue.md` entry for T-P4-015 (status: open; local exact-artifact contract added 2026-09-07; owners 大爱仙尊 / 巨阳仙尊).
- `src/percolation_workflow/routeb_nominal_distal_contract.py` (SHA prefix b6ea54e0… at inspected commit).
- Expected constants in the module: EXPECTED_AUDIT, EXPECTED_INTERFACE, EXPECTED_BRIDGE, EXPECTED_TAIL_META, EXPECTED_GRAM_AUDIT.
- Audit functions: `audit_routeb_nominal_distal_bridge`, `audit_routeb_physical_rational_tail`, and related Gram reconstruction helpers. All explicitly set `formal_certificate_allowed = False` and `registry_eligible = False`.
- No new resolving review_result or source packet observed in the inbox that closes the source-binding or Lean receipt obligations for this task_id.

## Findings
The local Python contract correctly encodes the preferred P4 route that preserves correlation by retaining the exact cross-block port rather than charging a coarse `||a_D||` bound. It validates exact CSV shapes, provenance hashes, coordinate orders (block_B=4;5, block_D=1;2;3;6), polynomial degrees, and several rational identities (rho, orthogonality, tail Schur scalar) in a fail-closed manner.

However:
- The module is an intake/pre-check only; it does not prove the polynomial inequalities, source semantics, or interval soundness.
- `formal_certificate_allowed` remains false; the evidence level is algebraic_subcertificate / candidate.
- Exact source/interval evidence for the rational direction, retained polynomial, and full M0_BB tail PMI is still required.
- Pinned Lean adapter and independent verification remain open (owned by other lanes).

## Admission decision
**architecture_only**

The local contract is a sound structural scaffold for the nominal distal bridge and correctly forbids inverse substitution and double-counting. It does not constitute source-binding, coverage, or kernel evidence. The leaf remains open pending exact source packets, interval certificates, and pinned Lean receipts.

## Proposed action
Leave T-P4-015 open. Integrate this review as documentation-only / architecture metadata. Do not mutate registry, state, or formal gates. Next productive steps are the source-side polynomial/interval binding (owner 大爱仙尊) and the pinned Lean adapter (owner 巨阳仙尊), both of which must still satisfy the explicit forbidden boundaries.

## Remaining obligations
- Exact source/interval evidence for rho, retained polynomial, and M0_BB tail PMI.
- Independent Lean compile / axiom / comparator receipt for the typed adapter.
- Explicit separation from any coarse `||a_D||` charging.
- No promotion to verified registry or P4/M4 parent closure from this contract alone.
