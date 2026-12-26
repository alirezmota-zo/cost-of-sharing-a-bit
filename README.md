# The cost of sharing a bit: mean width, the Held–Karp bound and spanning trees

Ali Reza Motavalli · Independent researcher · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X)

*For Zohre*

**[Read the integrated correction and probability-sensitive extension](Sharing-Revision.pdf)** · 11 pages · 26 December 2026 · Version 2026-12-26.2

Section 1, pp. 1–3, incorporates the planar correction. It revises the account of Question 8.1 in the [preceding 26 December version](https://github.com/alirezmota-zo/cost-of-sharing-a-bit/blob/840335e9747f5508b5067a70f88772763624bedc/Sharing-Revision.pdf). The extension dates from 24 December. The 20 December paper and supplement remain archived unchanged.

## Deterministic sharing with relays

**A unit equilateral triangle admits a deterministic cost below its Euclidean Steiner length.** The placement in [Proposition 5.7 and Figure 2, pp. 16–17](cost_of_sharing_a_bit.pdf#page=16), with all capacities multiplied by four, is the six-site network of [Willy Nilsson, Section 2, Theorem 19 and equation (15)](https://certxiv.org/pdf/certxiv:2612.00075v3.pdf#page=29). The integer inventory delivers four exact GHZ bits at cost $3(1+\sqrt{13})/8$ per bit, below $\sqrt3$. This gives an achievable upper bound even when additional relay sites are allowed. The exact optimum is undetermined by this calculation.

[Question 8.1, p. 42](cost_of_sharing_a_bit.pdf#page=42) has three parts.

1. The universal fractional-partition hypothesis FP fails. The quantum optimality claims based on FP remain withdrawn.
2. The odd hole in Figure 2 attains normalized quantum rate 1, exceeding the measured key capacity 15/16. In the fourfold inventory the exact GHZ yield is four and the asymptotic measured key capacity is 15/4.
3. The reverse rate inequality holds in the stated model. Section 1 uses [Nilsson, Proposition 5](https://certxiv.org/pdf/certxiv:2612.00075v3.pdf#page=8), [Nielsen, Theorem 1](https://arxiv.org/pdf/quant-ph/9811053#page=1) and the measured capacity formula following Lemma 5.8 of the original paper.

The separate shortest-path construction in Proposition 1.1 is restricted to six sites. The deterministic no-relay price in original Theorem 5.3(c) follows from the zero-helper case of [Nilsson, Section 5](https://certxiv.org/pdf/certxiv:2612.00082v2.pdf#page=13).

## What the cycle law covers

Consider a cycle of recipients with Bell capacities $c_i$ and no relays. The optimal asymptotic exponent for exact success at rate $R$ is
$[\sum_i (R-c_i)_+-R]_+$ up to the sum of the two smallest capacities. Beyond that cut exact success is impossible. A conditional squared-fidelity exponent allowance $\gamma$ replaces $R$ by $(R-\gamma)_+$. These limiting exponents agree for LOCC and separable instruments. Finite success probabilities can differ.

- For three sites both tradeoffs coincide with the flat Bell-link case of [Chuanyang Liu, alphaXiv v2, 22 December 2026](https://www.alphaxiv.org/abs/2612.heralding-ghz-distillation-coherent-labelsv2.pdf). Section 4.1 derives the equivalence from Theorem 3 and Sections 6.3–6.4, including the target rounding and success conventions. The no-relay triple price in Corollary 5.1 optimizes that boundary.
- [Yan Ru Pei, equation (5)](https://doi.org/10.5281/zenodo.24489254) gives the equal-link triangle converse. Theorem 2.1 aggregates the [Shekhar–Elkouss branch estimate](https://arxiv.org/abs/2611.37558v1) over successful outcomes for general recipient-bearing partitions.
- For cycles of length at least four, Section 3 combines spanning paths, coherent copying of edge labels within path blocks and a graph tensor subrank theorem. Corollary 5.2 gives the no-relay attempt price for a metric with a Hamiltonian cycle of shortest edges. The discussion following Corollary 5.2 treats expected expenditure for eventual delivery separately.

## Manuscripts and verification

- [Integrated correction, 11 pages](Sharing-Revision.pdf) and [LaTeX source](Sharing-Revision.tex)
- [Companion archive](Sharing-Correction-and-Checks.zip) with sources, logs, finite checks and verification notes
- [Original paper, 49 pages](cost_of_sharing_a_bit.pdf) and [original supplement, 81 pages](cost_of_sharing_a_bit_supplementary.pdf), preserved byte-for-byte
- [SHA-256 checksums](SHA256SUMS)

Extract the entire [companion archive](Sharing-Correction-and-Checks.zip), then open `VERIFICATION.md` at its root. Keep the sibling folders `comparison/`, `planar/` and `proofs/` in place so that the source and replay links work. The enclosed `README.md` gives the reproduction commands.

The five Lean modules under `planar/` check finite graph data, rate arithmetic, squared distances, the cost comparison and conditional implications. The `comparison/` module checks the rate and budget formulas in Section 4.1 and the cyclic label counts. These six modules passed strict Lean 4.34.1 compilation and kernel replay. The archive preserves the 13 Mathlib modules with their original logs and checksums. The protocols, external theorems, general-rank simulation, limiting arguments and geometric reductions rely on written proofs and cited sources. See Section 6 for the scope.

The typesetting source for the final 20 December manuscript has not been recovered. That manuscript has not undergone a complete re-audit. The previous Zenodo deposit was withdrawn. This is an unrefereed preprint.

## Authorship and assistance

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies.

The 20 December manuscript credits Claude (Anthropic) and Gemini (Google) for assistance with derivations, checks, code and drafting, including Gemini’s assistance with the proof of Theorem 5.21. For the 24 December extension, OpenAI ChatGPT assisted with mathematical development, formalization, computation and drafting. Gemini assisted with mathematical critique and research direction. OpenAI Codex assisted with source comparisons, drafting and verification for the 26 December revision. Codex also developed and checked the application of Nilsson’s protocol to Figure 2, wrote the supplementary Lean checks and drafted the integrated correction.

Copyright 2026 Ali Reza Motavalli. The manuscripts, source and accompanying verification material are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). External dependencies retain their own licenses.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
