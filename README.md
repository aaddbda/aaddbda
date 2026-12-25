# Wangchaohong Ke (`canary-kwch`)

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--2875--719X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-2875-719X)

Undergraduate researcher in Chemistry at **East China University of Science and Technology (ECUST)** (`kewangchaohong@gmail.com`).

Formalized counterexamples, explicit bounds, inverse-path certificates, proof-mining analyses, and reproducible computational audits in **spectral & chemical graph theory** and the **Collatz problem** using **Lean 4** and **C++17**.

## Archived Research Repositories (7-Repo Zenodo DOI Portfolio)

### Spectral & Chemical Graph Theory

| Repository | Version | Zenodo DOI | Verification Scale & Scope |
|---|---|---|---|
| [**laplacian-energy-counterexample-lean**](https://github.com/aaddbda/laplacian-energy-counterexample-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621230.svg)](https://doi.org/10.5281/zenodo.25621230) | Infinite-family disproof of Cazenave's Laplacian energy–independence number conjecture (`arXiv:2611.03879v2`, Table 1 #40) via $G_t = K_{3t-3} -_{\mathrm{bridge}} (K_{3t} - t P_3)$ ($t \ge 5$, smallest $n = 27$), formally verified in Lean 4.36.0 (zero floats, zero Sturm, standard axioms) + exhaustive $n = 10$ scan (`11,716,571` graphs; `v1.0.0` DOI [`25621231`](https://doi.org/10.5281/zenodo.25621231)) |
| [**kst-4reg-wiener-frontier-lean**](https://github.com/aaddbda/kst-4reg-wiener-frontier-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621232.svg)](https://doi.org/10.5281/zenodo.25621232) | Extending Knor–Škrekovski–Tepeh Conjecture 2 (min-Wiener chemical graphs are 4-regular) to $n = 43, 44$ via strengthened radius-3 Moore & neighbor-ball bounds and kernel-verified Lean 4.36.0 BFS certificates (zero `native_decide`; `v1.0.0` DOI [`25621233`](https://doi.org/10.5281/zenodo.25621233)) |

### Collatz Problem

| Repository | Version | Zenodo DOI | Verification Scale & Scope |
|---|---|---|---|
| [**collatz-explicit-density-e146**](https://github.com/aaddbda/collatz-explicit-density-e146) | `r130-v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25600854.svg)](https://doi.org/10.5281/zenodo.25600854) | Explicit Collatz predecessor bounds in Lean 4: **R130** prescribed first entries (`K = 764137, L = 425280`) accepted by Lean `4.35.0-rc2` `leanchecker` and **Nanoda**, plus `Direction2-410694`, `E146`, and `E135` |
| [**collatz-support-841**](https://github.com/aaddbda/collatz-support-841) | `v1.0.1` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25530581.svg)](https://doi.org/10.5281/zenodo.25530581) | Unconditional **Lean 4 + Nanoda** proof of a uniform `0.841` lower bound on distinct normalized Collatz residues with a common length and exponent sum (`2,480,058` integer inequalities) |
| [**collatz-cprime-explicit-lean**](https://github.com/aaddbda/collatz-cprime-explicit-lean) | `v1.1.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25604082.svg)](https://doi.org/10.5281/zenodo.25604082) | Quantitative constructivization of pruned inverse-tree collision bounds (`5` Lean 4.36 modules, `6,298` lines, **`355/355` theorems**, `4` zero-axiom): double de-compactification, single-`sInf` isolation, proof-mining barrier & zero-`sInf` Tao finitary metastability, `~7.88 × 10⁸` C++17 audits |
| [**collatz-abc-cycles-lean**](https://github.com/aaddbda/collatz-abc-cycles-lean) | `v2.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25600861.svg)](https://doi.org/10.5281/zenodo.25600861) | Conditional explicit bounds & zero-gap low-range classifications for generalized `qx + d` cycles via `openai/math` Family 383 (`15` Lean 4.36 modules, **`188/188` theorems**, mod-256 sieve, `1.5 × 10¹⁰` RX 7900 XT GPU scan; `v2.0.0` DOI [`25618894`](https://doi.org/10.5281/zenodo.25618894)) |
| [**collatz-fourier-certificates**](https://github.com/aaddbda/collatz-fourier-certificates) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25567717.svg)](https://doi.org/10.5281/zenodo.25567717) | Reproducible finite Fourier benchmarks (**`Global1–100`** ledger, `ShortSpectra`), documented **`Global96` out-of-sample stop-loss archive**, and standalone `Init`-only Lean 4 algebra/moment modules |

## Modular Umbrella Library

- [**CollatzLab**](https://github.com/aaddbda/CollatzLab) — Modular Lean `v4.36.0` library (`299+` modules, zero `sorry`): Krasikov–Lagarias `k = 12` (`0.85`), Terras/Korec density `1`, Eliahou/Simons–de Weger cycle bounds, and Tao 3-adic Fourier & first-passage infrastructure (`Apache-2.0`).

## Open-Source Collatz Formalization PRs

- [AxiomMath/CollatzPositiveDensity#6](https://github.com/AxiomMath/CollatzPositiveDensity/pull/6) — Optimize the explicit density exponent to `146`
- [anotb/collatz-density-local#1](https://github.com/anotb/collatz-density-local/pull/1) — Lower the intermediate visit threshold to clock level `322071`
- [anotb/collatz-density-local#2](https://github.com/anotb/collatz-density-local/pull/2) — Bound affine errors and weighted endpoint layers for inverse traces
- [anotb/collatz-density-local#3](https://github.com/anotb/collatz-density-local/pull/3) — Share the single-digit discard bound across routing proofs
- [anotb/collatz-bits#1](https://github.com/anotb/collatz-bits/pull/1) — Check all two-bit prescriptions at 109 and 110 steps by inverse search
- [hadamrd/collatzAI#1](https://github.com/hadamrd/collatzAI/pull/1) — Tighten averaged collision bounds at `θ = 0.504` and `0.505`
- [GettysburgResearch/collatz#257](https://github.com/GettysburgResearch/collatz/pull/257) — Prove the common 32-cell shift and its five-step minimality in Lean

## Verification & Academic Integrity Standards

- **Standard Lean 4 axioms only:** Zero `sorry`, zero `native_decide`, zero custom axioms (`[propext, Classical.choice, Quot.sound]` verified by `#print axioms` and CI).
- **Reproducible artifacts:** SHA-256 manifests paired with independent multi-threaded C++17 / Python verification suites and dual-kernel replay (`leanchecker` / Nanoda) where archived.
- **Strict scope transparency:** Explicit separation between unconditional theorems, conditional reductions, and negative controls / archived stop-loss results (no overstated forward density claims).
- **Licensing:** Apache-2.0 for code and formalizations; CC BY 4.0 for companion manuscripts.
