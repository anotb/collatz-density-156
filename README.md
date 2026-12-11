# Explicit positive density for Collatz convergence at $1/2^{2^{2^{156}}}$

Part of [collatz-density](https://github.com/anotb/collatz-density), which collects the paper, its verification scripts and all the Lean packages for these bounds.

Kenny Lau proved, and [Axiom Math formalized](https://github.com/AxiomMath/CollatzPositiveDensity/tree/c2e1f71e5ac8f54292d633cda70d23853c4e2c42), that a positive proportion of integers reach $1$ in logarithmic time under the Collatz map, with the explicit constant $1/2^{2^{2^{163}}}$. This project improves the constant for target $1$ to $1/2^{2^{2^{156}}}$. We prove that for every $N$, at least

$$\left\lfloor N/2^{2^{2^{156}}}\right\rfloor$$

of the odd $n<N$ reach $1$ within $\lfloor 10.46\log n\rfloor$ Collatz steps and within $\lfloor 3.4881\log n\rfloor$ accelerated Collatz steps. The step bounds and the counting convention are Lau's. The ordinary clock alone follows. A third theorem gives the constant $1/2^{2^{2^{118}}}$ assuming Korobov's 1972 bound for the sums $\sum_{x<P}e(a2^x/3^\alpha)$, stated in the Challenge as the hypothesis `KorobovThm4Base2`.

## Contribution

Lau's chain needs a seed: an odd $M$ in a prescribed residue class modulo $3^{q_*}$, $q_*\approx 2^{162}$, that reaches the target in one backward Syracuse step. The size of the seed sets the tower exponent. We replace it by a seed $s$ backward steps away, with the exponents of the path in disjoint windows of length $2\cdot 3^\ell$. A Fourier covering argument on $\mathbb{Z}/3^n$ shows that every residue class is reached, once the sums of $e(a2^x/3^t)$ over a window are small at every conductor $t$ in the relevant range. Those bounds come from 145 levels of 3-adic van der Corput differencing, starting from the cancellation over a full period of $2$ modulo $3^t$. At $\ell=s=2^{155}$ the seed is below $2^{2^{2^{156}-2}}$, and the rest of Lau's chain, which is reused unchanged, gives the density. The seed construction follows §7 of [Cinna Davis's notes](https://github.com/1337isnot1337/collatz/blob/4cb67ce4ef9c614cda1f5d560f67f852877a957f/research/lau-density-constants.md), which states this constant with a written proof. This project gives the Lean proof, with its own differencing schedule.

## Read the proof

- [Challenge.lean](Challenge.lean) and [Solution.lean](Solution.lean): the three statements, Lau's definitions, `KorobovThm4Base2` and the proof entry point.
- [Level/FormA/Elementary.lean](Level/FormA/Elementary.lean): the differencing schedule, the seed height and `density_unconditional`.
- [Level/FormA/VdC.lean](Level/FormA/VdC.lean): one level of 3-adic van der Corput differencing (`lemmaC`).
- [Level/FormA/Cover.lean](Level/FormA/Cover.lean), [Path.lean](Level/FormA/Path.lean), [Count.lean](Level/FormA/Count.lean) and [Main.lean](Level/FormA/Main.lean): the covering theorem, the multi-step Syracuse path and the count of admissible exponent tuples.
- [Level/FormA/Korobov.lean](Level/FormA/Korobov.lean): the conditional route at $1/2^{2^{2^{118}}}$.
- [Level/Param.lean](Level/Param.lean) and [Level/clock_mninternal.lean](Level/clock_mninternal.lean): Lau's final count with a multi-step seed of parametric height. [Level/Final.lean](Level/Final.lean) also holds an earlier conditional route at $1/2^{2^{353}}$, which the Challenge does not use.
- [NOTICE](NOTICE) and [provenance/upstream-files.json](provenance/upstream-files.json): the 1039 unchanged upstream files and what was added.
- [Project metadata](formalization.yaml): sources, authorship and tool use.

## Build

Install [elan](https://github.com/leanprover/elan), then run from the repository root:

```sh
lake exe cache get
lake build Challenge Solution
lake comparator
```

`lake comparator` needs Linux and [bubblewrap](https://github.com/containers/bubblewrap). `python scripts/check_upstream.py` checks the vendored files against the upstream commit. Locally, at commit `3a7822e`, `lake comparator` passed with Lean's kernel and nanoda, and `lake comparator --paranoid` also passed Lean's paranoid checker and lean4lean; con-leche ran out of memory at an 18 GiB cap.

Rahil Banthia, with assistance from Anthropic's Claude (via Claude Code), OpenAI's GPT (via Codex) and Google's Gemini (via Antigravity). [Apache-2.0](LICENSE); upstream credit and license are preserved in [NOTICE](NOTICE).
