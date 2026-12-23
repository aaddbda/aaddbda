# Wangchaohong Ke (canary-kwch)

Formalized explicit bounds, inverse-path certificates, and reproducible Fourier benchmarks for the Collatz problem in Lean 4.

## Original repositories

| Repository | Scope & status | License |
|---|---|---|
| [CollatzLab](https://github.com/aaddbda/CollatzLab) | Modular Lean `v4.36.0` library (299 modules, zero `sorry`): Krasikov–Lagarias `k = 12` (`0.85`), Terras/Korec density `1`, Eliahou/Simons–de Weger cycle bounds, and Tao 3-adic Fourier & first-passage infrastructure | Apache-2.0 |
| [collatz-support-841](https://github.com/aaddbda/collatz-support-841) | Unconditional Lean 4 + Nanoda proof of a uniform `0.841` lower bound on distinct normalized Collatz residues with a common length and exponent sum (`v1.0.0`) | Apache-2.0 |
| [collatz-explicit-density-e146](https://github.com/aaddbda/collatz-explicit-density-e146) | Explicit Collatz predecessor bounds and inverse paths in Lean 4 — `E146`/`E135` records plus `R130` (`K = 764137`, `L = 425280`) and `Direction2` (`410694`) research prereleases | Apache-2.0 |
| [collatz-fourier-certificates](https://github.com/aaddbda/collatz-fourier-certificates) | Reproducible finite Fourier benchmarks (`Global18–88`, including `Global74–88` shared-weight split & negative controls, 18-panel ledger, `ShortSpectra`) and standalone `Init`-only Lean 4 algebra/moment modules (`Global74-88/lean`, `FiniteMoments`) | Apache-2.0 |

## Open-source Collatz formalization PRs

- [AxiomMath/CollatzPositiveDensity#6](https://github.com/AxiomMath/CollatzPositiveDensity/pull/6) — Optimize the explicit density exponent to `146`
- [anotb/collatz-density-local#1](https://github.com/anotb/collatz-density-local/pull/1) — Lower the intermediate visit threshold to clock level `322071`
- [anotb/collatz-density-local#2](https://github.com/anotb/collatz-density-local/pull/2) — Bound affine errors and weighted endpoint layers for inverse traces
- [anotb/collatz-density-local#3](https://github.com/anotb/collatz-density-local/pull/3) — Share the single-digit discard bound across routing proofs
- [anotb/collatz-bits#1](https://github.com/anotb/collatz-bits/pull/1) — Check all two-bit prescriptions at 109 and 110 steps by inverse search
- [hadamrd/collatzAI#1](https://github.com/hadamrd/collatzAI/pull/1) — Tighten averaged collision bounds at `θ = 0.504` and `0.505`
- [GettysburgResearch/collatz#257](https://github.com/GettysburgResearch/collatz/pull/257) — Prove the common 32-cell shift and its five-step minimality in Lean

## Verification standards

- No `sorry`, no custom axioms, and no `native_decide` in finalized Lean 4 statements (standard axioms only).
- Reproducible SHA-256 manifests and independent Python/C++ arithmetic checks alongside Lean exports.
- Dual-kernel replay (Lean 4 and Nanoda) where archived.
- Clear separation between unconditional theorems, research prereleases pending full replay, and conditional finite-sample experiments.
