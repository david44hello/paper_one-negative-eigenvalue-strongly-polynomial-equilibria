# One Negative Eigenvalue Yields Strongly Polynomial Equilibrium Computation, While Two Are PPAD-Complete

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (First version: December 13, 2026; This version: December 17, 2026)  
**Preprint:** [Zenodo DOI 10.5281/zenodo.25175114](https://doi.org/10.5281/zenodo.25175114) | [Hexagon 2612.01927](https://hexagonmath.org/2612.01927)

## Summary

We prove exact complexity dichotomies separating one from two negative eigenvalues across continuous equilibrium computation, nonconvex quadratic optimization, and unbounded complementarity over polyhedra. When the operator's symmetric part restricted to the polyhedron's affine direction space has at most one negative eigenvalue, deterministic strongly polynomial algorithms over arbitrary real inputs solve compact and unbounded affine variational inequalities (returning a solution or nonpositive recession direction), decide quadratic boundedness and compute exact relative local minimizers with certified optimality radii (separating local minimization from NP-hard global minimization), jointly solve total P-matrix and strictly copositive complementarity, and compute exact equilibria of rank-one bilinear games, one-positive-eigenvalue symmetric games, and scalar-feedback variational inequalities. At two negative eigenvalues, matching sharp barriers hold: PPAD-completeness for sparsity-two bimatrix games, sparsity-four symmetric games and unit-cube variational inequalities, and entrywise-positive complementarity; NP-hardness to approximate any local minimizer within distance < 1/2; and coNP-completeness of deciding boundedness below. Several steps of the proofs are verified in Lean.

## Repository Contents

- `paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v2.pdf` — Manuscript (`v2`, 30 pages; MD5 `8d3788ddeb2f7d50bb3e11ad2d15f5d4`)
- `paper/one_negative_eigenvalue_strongly_polynomial_equilibria_v2.tex` — Public LaTeX source (MD5 `e8d8ff9eab7016b3a09c5dc499ccd6e7`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Several steps of the proofs are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_one-negative-eigenvalue-strongly-polynomial-equilibria/tree/v2.01/lean) (Apache-2.0).

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).
