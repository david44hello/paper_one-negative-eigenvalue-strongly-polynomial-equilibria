# One Negative Eigenvalue Yields Strongly Polynomial Equilibrium Computation, While Two Are PPAD-Complete

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**First version:** December 13, 2026 (publicly released 2026-12-14, 03:35 UTC on GitHub / 03:41 UTC on Zenodo)  
**Preprint:** [MathPreprints: SQHCV.IGTSH](https://mathpreprints.org/SQHCV.IGTSH) · [Zenodo (latest version): 10.5281/zenodo.25175114](https://doi.org/10.5281/zenodo.25175114) · [Zenodo (`v4`): 10.5281/zenodo.25549743](https://doi.org/10.5281/zenodo.25549743) · [Zenodo (`v3`): 10.5281/zenodo.25439516](https://doi.org/10.5281/zenodo.25439516) · [Zenodo (`v2`): 10.5281/zenodo.25344945](https://doi.org/10.5281/zenodo.25344945) · [Zenodo (`v1`): 10.5281/zenodo.25175115](https://doi.org/10.5281/zenodo.25175115) · [Hexagon: 2612.01927](https://hexagonmath.org/2612.01927)  
**Palomar Registry:** [PALOMAR-2026-12-18-000047 (version 1)](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000047&version=1)

[Read the v4 paper](paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v4.pdf) · [v4 LaTeX source](paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v4.tex)

## Abstract

We prove exact complexity dichotomies separating one from two negative eigenvalues across continuous equilibrium computation, nonconvex quadratic optimization, and unbounded complementarity over polyhedra. When the operator's symmetric part restricted to the polyhedron's affine direction space has at most one negative eigenvalue, deterministic strongly polynomial algorithms over arbitrary real inputs solve compact and unbounded affine variational inequalities (returning a solution or nonpositive recession direction), decide quadratic boundedness and compute exact relative local minimizers with certified optimality radii (separating local minimization from NP-hard global minimization), jointly solve total P-matrix and strictly copositive complementarity, and compute exact equilibria of rank-one bilinear games, one-positive-eigenvalue symmetric games, and scalar-feedback variational inequalities. At two negative eigenvalues, matching sharp barriers hold: PPAD-completeness for sparsity-two bimatrix games, sparsity-four symmetric games and unit-cube variational inequalities, and entrywise-positive complementarity; NP-hardness to approximate any local minimizer within distance < 1/2; and coNP-completeness of deciding boundedness below.

## Lean 4 Verification

Lean 4 source: [`tree/v2.01/lean`](https://github.com/david44hello/paper_one-negative-eigenvalue-strongly-polynomial-equilibria/tree/v2.01/lean) (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at [PALOMAR-2026-12-18-000047](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000047&version=1) ). One compared theorem (`OrthantReduction.local_min_dichotomy`) is proved from Lean's three standard axioms, covering the matrix reduction in Theorem 1.6(1)–(2): the explicit diagonal shift of a symmetric integer matrix, negative-inertia preservation on the unit cube and padded and doubled simplices, and decoding orthant boundedness from any approximation within $\ell_\infty$ distance $\delta < 1/2$ or from isolated local minimizers. The same repository includes twelve additional supporting declarations (outside the `comparator` check) for Proposition 2.1, the closedness and convexity parts of Lemma 2.2, and algebraic and geometric reduction steps used in Theorems 1.1–1.6. Theorems 1.1–1.6 themselves — including the strongly polynomial algorithms, bit-complexity bounds, Brouwer nonemptiness, Euclidean implication, complexity classifications, and cited hardness reductions — are not formalized as stated.

## Repository Contents

- `paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v4.pdf` — Manuscript (`v4`, 31 pages)
- `paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v4.tex` — Public LaTeX source
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | RFC 3161 (DigiCert): `2026-12-20 05:25:49 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980881** (`2026-12-20 05:29:26 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-23 02:50:33 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981266** (`2026-12-23 03:27:48 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
