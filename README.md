# One Negative Eigenvalue Yields Strongly Polynomial Equilibrium Computation, While Two Are PPAD-Complete

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 19, 2026)  
**Preprint:** [Zenodo (`v3`): 10.5281/zenodo.25439516](https://doi.org/10.5281/zenodo.25439516) · [Zenodo (`v2`): 10.5281/zenodo.25344945](https://doi.org/10.5281/zenodo.25344945) · [Zenodo (`v1`): 10.5281/zenodo.25175115](https://doi.org/10.5281/zenodo.25175115) · [Zenodo (latest version): 10.5281/zenodo.25175114](https://doi.org/10.5281/zenodo.25175114) · [Hexagon: 2612.01927](https://hexagonmath.org/2612.01927)  
**Palomar Registry:** [PALOMAR-2026-12-18-000047 (version 1)](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000047&version=1)

[Read the v3 paper](paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf) · [v3 LaTeX source](paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v3.tex)

## Summary

We prove exact complexity dichotomies separating one from two negative eigenvalues across continuous equilibrium computation, nonconvex quadratic optimization, and unbounded complementarity over polyhedra. When the operator's symmetric part restricted to the polyhedron's affine direction space has at most one negative eigenvalue, deterministic strongly polynomial algorithms over arbitrary real inputs solve compact and unbounded affine variational inequalities (returning a solution or nonpositive recession direction), decide quadratic boundedness and compute exact relative local minimizers with certified optimality radii (separating local minimization from NP-hard global minimization), jointly solve total P-matrix and strictly copositive complementarity, and compute exact equilibria of rank-one bilinear games, one-positive-eigenvalue symmetric games, and scalar-feedback variational inequalities. At two negative eigenvalues, matching sharp barriers hold: PPAD-completeness for sparsity-two bimatrix games, sparsity-four symmetric games and unit-cube variational inequalities, and entrywise-positive complementarity; NP-hardness to approximate any local minimizer within distance < 1/2; and coNP-completeness of deciding boundedness below. Parts of the results are verified in Lean.

## Repository Contents

- `paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v3.pdf` — Manuscript (`v3`, 31 pages; MD5 `d149f7f04e02b5f7f34a871330fa36be`)
- `paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v3.tex` — Public LaTeX source (MD5 `78841b5c9bc6a1e54a14a065e9d7c1de`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Parts of the results are verified in Lean 4 using standard axioms, checked with `lake comparator` using `nanoda 0.4.32`, and registered on Palomar at [PALOMAR-2026-12-18-000047 (version 1)](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000047&version=1); Lean source at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_one-negative-eigenvalue-strongly-polynomial-equilibria/tree/v2.01/lean) (Apache-2.0). The compared theorem covers the matrix reduction and sup-distance decoding in the proof of Theorem 1.6, alongside twelve supporting steps including the equivalences in Proposition 2.1, the closedness and convexity results in Lemma 2.2, and reductions in the proofs of Theorems 1.1–1.5; the complexity classifications, hardness sources, bit-complexity accounting, and strongly polynomial algorithms remain outside the formalization.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | RFC 3161 (DigiCert): `2026-12-20 05:25:49 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980881** (`2026-12-20 05:29:26 UTC`)

The tag-time `SHA256SUMS` manifest certified by each proof is preserved verbatim at its release tag.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
