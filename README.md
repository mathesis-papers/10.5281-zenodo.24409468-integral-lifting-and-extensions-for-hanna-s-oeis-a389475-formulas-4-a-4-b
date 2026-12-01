# Integral lifting and extensions for Hanna's OEIS A389475, Formulas (4.a)–(4.b): complements to Perez Fontelles (2026) and Dong (2026)

**Authors:** Haobo Ma, Wenlin Zhang

For Hanna's OEIS A389475, Formulas (4.a)–(4.b), we give integral lifting proofs and parameter extensions, together with alternative proofs of the A389472 congruences proved by Perez Fontelles (2026) and Dong (2026). The normalized rational series satisfying A(3x^2)=2x^2+A(x)^2−2A(x)^3 has integral coefficients and satisfies A(x)^3≡A(x^3) and A(x)^2≡x^2+2A(x^3) modulo three. A coefficient recursion with diagonal −2 has even numerators by characteristic-two Frobenius. The same lifting proves A389474, Formulas (3)–(4), including B(x)^2≡x^2+2x^3 modulo nine. Binomial descent reproves both A389472 congruences. An integral product links A389472 to A350432, classifies the free second coefficient, and proves the stated golden-ratio convergence radius.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24409469](https://doi.org/10.5281/zenodo.24409469)
- Concept DOI: [https://doi.org/10.5281/zenodo.24409468](https://doi.org/10.5281/zenodo.24409468)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [hanna-a389475-integral-lifting-congruences](https://mathesis-omega-research.apps.chrono-ai.fun/papers/hanna-a389475-integral-lifting-congruences?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Integral lifting and extensions for Hanna's OEIS A389475, Formulas (4.a)–(4.b): complements to Perez Fontelles (2026) and Dong (2026). Mathesis, version 2. https://doi.org/10.5281/zenodo.24409469

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S1/Recurrence/Invariants/HannaTripleSquareFrobeniusModThree.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S1/Recurrence/Invariants/HannaTripleSquareFrobeniusModThree.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S1/Recurrence/Invariants/HannaTripleSquareFrobeniusModThree.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S1/Recurrence/Invariants/HannaTripleSquareFrobeniusModThree.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S1/Recurrence/Invariants/HannaTripleSquareFrobeniusModThree.lean) | No public receipt |
| Corollary (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/074df09ddbbef1843ddb383577bfaa827f753e36/D5/S1/Recurrence/Invariants/HannaTripleSquareFrobeniusModThree.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
