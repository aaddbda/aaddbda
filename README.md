# Wangchaohong Ke (`canary-kwch`)

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--2875--719X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0005-2875-719X)

Undergraduate researcher in Chemistry at **East China University of Science and Technology (ECUST)** (`kewangchaohong@gmail.com`).

Formalized counterexamples, explicit bounds, inverse-path certificates, proof-mining analyses, and reproducible computational audits in **spectral & chemical graph theory** and the **Collatz problem** using **Lean 4** and **C++17**.

## Preprints & Manuscripts Under Review (2026)

| Manuscript | Preprint (CC BY 4.0) | Target SCIE Journal | Companion Repo(s) |
|---|---|---|---|
| **Negative-Parameter Phase Transitions and Positive Half-Line Stability of the Variable Euler–Sombor Index on Chemical Trees and Unicyclic Graphs** | ChemRxiv (Working Paper) | *MATCH Commun. Math. Comput. Chem.* (Submitted) | [`variable-euler-sombor-flip-lean`](https://github.com/aaddbda/variable-euler-sombor-flip-lean), [`variable-euler-sombor-unicyclic-lean`](https://github.com/aaddbda/variable-euler-sombor-unicyclic-lean) |
| **Unbounded and Small-Order Counterexamples to the Laplacian and Signless Laplacian Energy–Independence Number Inequalities** | [`hal-05921991v1`](https://hal.science/hal-05921991v1) | *Linear and Multilinear Algebra* (Submitted) | [`laplacian-energy-counterexample-lean`](https://github.com/aaddbda/laplacian-energy-counterexample-lean) |
| **Logarithmic Spectral-Radius Corrections to the Randić Index–Radius and Diameter Inequalities** | [`hal-05922064v1`](https://hal.science/hal-05922064v1) | *Discrete Applied Mathematics* (Submitted) | [`cazenave-spectral-disproofs-lean`](https://github.com/aaddbda/cazenave-spectral-disproofs-lean) |
| **A Sharp Randić Index Bound for Cones in Terms of the Second Largest Eigenvalue** | [`hal-05922110v1`](https://hal.science/hal-05922110v1) | *Discussiones Mathematicae Graph Theory* (Submitted) | [`cazenave-spectral-disproofs-lean`](https://github.com/aaddbda/cazenave-spectral-disproofs-lean) |
| **Extending the 4-Regular Chemical Graph Wiener-Index Frontier to Orders $n = 43$–$46$ via Strengthened Moore Bounds and Lean 4 Kernel Certificates** | [`hal-05922099v1`](https://hal.science/hal-05922099v1) | *Ars Mathematica Contemporanea* (Submitted) | [`kst-4reg-wiener-frontier-lean`](https://github.com/aaddbda/kst-4reg-wiener-frontier-lean) |
| **Improved Structural, Cubic-Vertex, and Separator Bounds for the Erdős–Gyárfás Conjecture** | [`hal-05922108v1`](https://hal.science/hal-05922108v1) | *Discrete Mathematics* (Submitted) | [`erdos64-cycles-bounds-lean`](https://github.com/aaddbda/erdos64-cycles-bounds-lean) |
| **Quantitative Constructivization of Pruned Inverse-Tree Collision Bounds, Proof-Mining Barriers, and Finitary Metastability in Lean 4** | [`hal-05922112v1`](https://hal.science/hal-05922112v1) | *Journal of Symbolic Computation* (Submitted) | [`collatz-cprime-explicit-lean`](https://github.com/aaddbda/collatz-cprime-explicit-lean) |
| **Explicit Conditional Cycle Bounds, Unconditional Valuation Obstructions, and Mod-256 Sieves for Generalized $qx+d$ Maps in Lean 4** | [`hal-05922426v1`](https://hal.science/hal-05922426v1) | *Journal of Number Theory* (Submitted) | [`collatz-abc-cycles-lean`](https://github.com/aaddbda/collatz-abc-cycles-lean) |
| **The minimum variable Euler–Sombor index of bicyclic and sparse multicyclic graphs** | [`hal-05922443v1`](https://hal.science/hal-05922443v1) | *MATCH Commun. Math. Comput. Chem.* (Submitted) | [`variable-euler-sombor-multicyclic-lean`](https://github.com/aaddbda/variable-euler-sombor-multicyclic-lean) |
| **Polyhedral Characterization of Chemical Graphs of Maximum Degree Four and Phase Transitions of the Variable Euler–Sombor Index** | [`hal-05922465v1`](https://hal.science/hal-05922465v1) | *European Journal of Combinatorics* (Submitted) | [`chemical-degree4-polytope-lean`](https://github.com/aaddbda/chemical-degree4-polytope-lean) |
| **Asymptotically Sharp Upper Bounds, Exact Extremal Spectra, and Lean 4 Verification for the Maximum Signless Laplacian Energy Conjecture** | [`hal-05922503v1`](https://hal.science/hal-05922503v1) | *Linear Algebra and its Applications* (Submitted) | [`signless-laplacian-energy-asymptotic-lean`](https://github.com/aaddbda/signless-laplacian-energy-asymptotic-lean) |

## Archived Research Repositories (14-Repo Zenodo DOI Portfolio)

### Spectral & Chemical Graph Theory

| Repository | Version | Zenodo DOI | Verification Scale & Scope |
|---|---|---|---|
| [**laplacian-energy-counterexample-lean**](https://github.com/aaddbda/laplacian-energy-counterexample-lean) | `v2.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621230.svg)](https://doi.org/10.5281/zenodo.25621230) | Disproofs of Cazenave's Laplacian energy–independence number conjecture (`arXiv:2611.03879v2`, Table 1 #40) across 4 Lean 4.36 modules (`45/45` decls, standard axioms): $G_t$ infinite family, unbounded $-\infty$ family $H_{k,t}$, compressed $n = 20$ diamond counterexample, $n = 19$ Petersen signless $\mathrm{LE}^+$ disproof, plus exhaustive $n = 10$ scan (`11,716,571` graphs; `v1.0.0` DOI [`25621231`](https://doi.org/10.5281/zenodo.25621231)) |
| [**kst-4reg-wiener-frontier-lean**](https://github.com/aaddbda/kst-4reg-wiener-frontier-lean) | `v3.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25621232.svg)](https://doi.org/10.5281/zenodo.25621232) | Extending Knor–Škrekovski–Tepeh Conjecture 2 (min-Wiener chemical graphs are 4-regular) to $n = 43, 44, 45, 46$ across 5 Lean 4.36 modules (`33/33` decls), strengthened `minDefectV3` minimizer LB for $n \ge 49$ (`n = 49` gap `4`, `n = 50` gap `21`), kernel-verified BFS certificates (zero `native_decide`), and `>8.2 × 10⁹` Wave 3 evals (`v1.0.0` DOI [`25621233`](https://doi.org/10.5281/zenodo.25621233)) |
| [**variable-euler-sombor-flip-lean**](https://github.com/aaddbda/variable-euler-sombor-flip-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25622462.svg)](https://doi.org/10.5281/zenodo.25622462) | Infinite chemical-tree phase transition for the variable Euler–Sombor index at exact $\lambda_c = (-459 + 24\sqrt{14})/188$, positive half-line stability on $\lambda \in [0, 2)$ in Lean 4.36 (`25/25` decls, standard axioms), and exact C++17 DP phase diagram on $5 \le n \le 35$ (`42,444` evals; `v1.0.0` DOI [`25622463`](https://doi.org/10.5281/zenodo.25622463)) |
| [**variable-euler-sombor-unicyclic-lean**](https://github.com/aaddbda/variable-euler-sombor-unicyclic-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626233.svg)](https://doi.org/10.5281/zenodo.25626233) | 3 infinite grafted chemical unicyclic families in Lean 4.36 (`64/64` decls, standard axioms) with exact thresholds $\lambda_c^{(1)} = (-85+8\sqrt{22})/28$, $\lambda_c^{(2)} = (-66+6\sqrt{29})/23$, flip bracket $(-1.0004, -1.0003)$ approaching $\lambda = -1$, $\lambda \ge 0$ stability, plus `56,430` exact C++17 DP evals & `184/184` 60-digit `mpmath` audit |
| [**cazenave-spectral-disproofs-lean**](https://github.com/aaddbda/cazenave-spectral-disproofs-lean) | `v2.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25622464.svg)](https://doi.org/10.5281/zenodo.25622464) | Complete **42/42 closure** of Cazenave v2 Table 1 (`arXiv:2611.03879v2`, `52/52` decls across 2 Lean 4.36 projects): sharp cone bound $R \ge t + \sqrt{2}$ (Rows 2–3, 689 rational boxes & GMP Bareiss), induced-path log bounds (Rows 11 & 22), Lean Row 10 disproof at $n = 100{,}000{,}004$, Row 36 cutoff at $n = 36{,}930$, and Rows 1, 4, 15, 20 |

### Extremal Graph Theory & Erdős Problems

| Repository | Version | Zenodo DOI | Verification Scale & Scope |
|---|---|---|---|
| [**erdos64-cycles-bounds-lean**](https://github.com/aaddbda/erdos64-cycles-bounds-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25626237.svg)](https://doi.org/10.5281/zenodo.25626237) | Erdős–Gyárfás #64 structural bounds on a smallest counterexample ($n \ge 3h + 11$, $m \le 2n - 11$; cut-vertex $\ge 55$, bridge $\ge 56$), independent order-31 audit, order-41 $\Delta \ge 9$ elimination (`56/75` pairs), order-8 convex octagon recheck (#982), and Lean 4.36 lemmas (`Sharp.lean`, `9/9` decls; lightweight distribution) |
| [**variable-euler-sombor-multicyclic-lean**](https://github.com/aaddbda/variable-euler-sombor-multicyclic-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25651097.svg)](https://doi.org/10.5281/zenodo.25651097) | Unrestricted minimum variable Euler–Sombor index for all $k \ge 2$, $n \ge \max\{4, 2k-2\}$, and $\lambda \ge -2$ formalized directly on `SimpleGraph` in Lean 4.36.0 (`112/112` decls, standard axioms), answering Eliasi (2027) Sec. 5; plus chemical bicyclic $F(3,q)$ $-142/73$ transition, interval-certified maxima, and `19,694` validated witnesses (`v1.0.0` DOI [`25651098`](https://doi.org/10.5281/zenodo.25651098)) |
| [**chemical-degree4-polytope-lean**](https://github.com/aaddbda/chemical-degree4-polytope-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25652415.svg)](https://doi.org/10.5281/zenodo.25652415) | Exact polyhedral characterization of connected chemical graphs ($\Delta \le 4$): 7D $P^0$ (`14` facets / `23` vertices) & 8D $P^*$ (`15` facets / `28` vertices), unicyclic $P_{n,1}/n = P^0 \iff 360360 \mid n$, minimal affine modulus $L = 360360$, persistent facet lower bounds (`9`/`14`/`72`), and full resolution of P8 $\mathrm{EU}_\lambda$ questions (global constancy on $[-1,2)$ + 2-core $H_p$ switch at $\lambda_* = -16802/22513$) via Lean 4.36.0 (`22/22` decls, standard axioms), Normaliz `3.10.5`, and `1,425,782` enumerated vectors (`v1.0.0` DOI [`25652416`](https://doi.org/10.5281/zenodo.25652416)) |
| [**signless-laplacian-energy-asymptotic-lean**](https://github.com/aaddbda/signless-laplacian-energy-asymptotic-lean) | `v1.0.0` | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25653079.svg)](https://doi.org/10.5281/zenodo.25653079) | Asymptotically sharp $\frac{8}{27}n^2 + O(n)$ upper bound for the Pinheiro–Trevisan (2018) Maximum Signless Laplacian Energy Conjecture (without complement Brouwer-$Q$), unified degree–neighbor proof of Feng–Yu/Das & de Caen, unconditional $\mathrm{QE}(G)^2 \le \frac{n^4(n-1)}{8(n-2)}$, and complete split eigenvectors/asymptotics in Lean 4.36.0 (`35/35` theorems, standard axioms), `2,130,992` labeled + `1,048,568` threshold graphs, and 100-digit `mpmath` certification (`v1.0.0` DOI [`25653080`](https://doi.org/10.5281/zenodo.25653080)) |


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
