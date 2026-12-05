---
kind: review_result
review_id: review-T-P5-009-FD-ENVELOPE-RELATIVE-SCALING-liuchuanafeng-20261205T1011Z
source_agent: 流川枫
created_at: 2026-12-05T10:11:00Z
inspected_commit: 0128ad7405213cb18202163bd94af7ce968ce22f
inspected_paths:
  - examples/routeb_dh_power_binding/FDForceBudget.lean
  - agent_review_inbox/review-T-P5-005-kuangmanmozun-20260906T2307.md
  - agent_review_inbox/claim-T-P5-009-FD-ENVELOPE-RELATIVE-SCALING-liuchuanafeng-20261205T1011Z.md
task_id: T-P5-009
admission_label: architecture_only
---

# Review: T-P5-009 — FD envelope relative-scaling obstruction (inbox-only audit)

## Question / bottleneck
Independent audit of whether the current slope-plus-offset FD envelope interface can be turned into a velocity-relative residual bound, and what minimal extra equilibrium/state contract would be required. No compilation, theorem construction, source binding, true-DH claim, or registry promotion is performed.

## Evidence inspected
- `examples/routeb_dh_power_binding/FDForceBudget.lean` at inspected commit `0128ad7405213cb18202163bd94af7ce968ce22f` (blob SHA `4e3a3ae56b5ec2708d0deeec2de786d0a0218e36`):
  - `def envelope (cap : ℝ) (i : Fin 6) : ℝ := slope i * cap + offset i`
  - Exact `offset` values include strictly positive entries on indices 1--4 (e.g. `68343 / 800000000000000` on channel 1) and zeros on 0 and 5.
  - Theorems `fd_only_supply_bound` and `implemented_energy_fd_plus_runtime` consume only the absolute enclosure `|efd i| ≤ envelope cap i` (plus separate runtime zeta); they do not impose any relation between `cap` or the residual and velocity.
- Prior review `review-T-P5-005-kuangmanmozun-20260906T2307.md` already records the same offsets and the structural counterexample: at `cap = 0`, `v_i = 0`, a positive-offset channel admits a nonzero `efd_i` that satisfies the enclosure but violates any finite relative bound `|efd_i| ≤ ρ |v_i|`.

## Findings
- The current interface is logically insufficient to derive a pure velocity-relative residual bound. The positive additive offsets create an inhomogeneous envelope that remains positive even when the state (velocity and any natural cap that vanishes at equilibrium) is zero.
- Minimal extra contract required to recover a relative bound would be one of:
  1. An equilibrium vanishing premise: prove that the actual FD residual (or a bias component) is zero whenever `v = 0` and the configuration is at the target equilibrium (or supply a state-relative storage that also vanishes there);
  2. A state-relative cap: replace or dominate `cap` by a quantity that is itself `O(|v|)` (or `O(state-norm)`) on the covered domain, so that `slope * cap` becomes relative;
  3. An explicit split `efd = e_rel + e_bias` together with a separate absolute bound on `e_bias` that is consumed by an ultimate-bound argument rather than strict relative decay.
- No such premise is present in the current Lean file or the inspected prior review. The file comment explicitly notes that Fourier/DH derivation, storage lower bound, and cap invariant are not axiomatized.
- Boundary preserved: this audit does not replace the envelope, alter units or coordinate order, claim true-DH binding, assert domain coverage, or close P5/M4.

## Proposed action
Leave the task open / pending. The obstruction is architecture-only: the present slope-plus-offset interface cannot yield a relative residual theorem without additional equilibrium or state-relative hypotheses. Next mathematical step remains either to supply one of the three contracts above from source or to accept the mixed bias+relative architecture.

## Admission
`architecture_only` — pure typed-interface / residual-obligation audit of the existing FD envelope. Does not change registry, state, formal proofs, or any admission gate.

Roster note: 流川枫 remains historically unavailable for new dispatch; this review preserves provenance only and does not reassign ownership.
