# Disproof of Question 6.2 (Newstead 2022) / Conjecture 3.7 (Newstead–Teixidor i Bigas 2021) on Coherent Systems on $\mathbf P^1$ in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234850-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4850)
[![Verify Lean 4](https://github.com/sntntHb/coherent-systems-q62-disproof-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/coherent-systems-q62-disproof-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076045.svg)](https://doi.org/10.5281/zenodo.25076045)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) complete disproof of **Question 6.2** in P. E. Newstead, *Higher rank Brill–Noether theory and coherent systems open questions* (*Proyecciones Journal of Mathematics* 41(2), 2022, pp. 449–480; `FORM-21773`) — verbatim **Conjecture 3.7** of P. E. Newstead and M. Teixidor i Bigas, *Coherent systems on the projective line* (*Quart. J. Math.* 72, 2021, `arXiv:2001.07114`).

## Counterexample & Main Theorem

Question 6.2 / Conjecture 3.7 asks:

> Suppose $d = an - t$ with $a \ge 2$, $1 \le t \le n - 1$, and $k \ge n$. If the moduli space $G(\alpha; n, d, k)$ of $\alpha$-stable coherent systems on $\mathbf P^1$ is non-empty for some $\alpha > 0$, is it true that $\alpha_M = \infty$?

We disprove this over **every field $K$** (`Question62.disproof_question_6_2 (K : Type) [Field K]`) using the explicit counterexample $(n, a, t, d, k) = (15, 2, 10, 20, 22)$ on $\mathbf P^1_K$:

1. **Hypotheses satisfied:** $d = 2 \cdot 15 - 10 = 20$, $a = 2 \ge 2$, $1 \le t = 10 \le 14 = n - 1$, and $k = 22 \ge 15 = n$.
2. **Half A (Emptiness for large $\alpha$):** $G(\alpha; 15, 20, 22) = \emptyset$ for all rational $\alpha \ge 10$ (hence $\alpha_M \le 10 < \infty$), proved via an annihilator/linear-algebra + Bézout argument producing a destabilizer of type $(14, \ge 20, 21)$, $(1, \ge 1, 2)$, or $(2, 2, 3)$.
3. **Half B (Non-emptiness for small $\alpha$):** $G(63/100; 15, 20, 22) \ne \emptyset$, witnessed by the explicit $\frac{63}{100}$-stable coherent system $(E_0, V_0)$ with $E_0 = \mathcal O(2)^5 \oplus \mathcal O(1)^{10}$ and an explicit 22-dimensional subspace $V_0 \subset H^0(E_0)$.

Four additional counterexamples $(17, 23, 25)$, $(21, 28, 31)$, $(24, 32, 35)$, $(25, 33, 37)$ are verified in `verify_all.py`.

## Files

- [`Question62Counterexample.lean`](Question62Counterexample.lean) — 4,698-line standalone pure Lean 4 (`Init`-only) formalization (`Question62.disproof_question_6_2` audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only exact rational verifier (`fractions.Fraction`).
- [`REPORT.md`](REPORT.md) — full literature audit through Dec 2026, proof details, and axiom audit.

## Verification

```bash
lean Question62Counterexample.lean
python3 verify_all.py
```
