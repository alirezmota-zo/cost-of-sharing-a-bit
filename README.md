# The cost of sharing a bit: mean width, the Held–Karp bound and spanning trees

Ali Reza Motavalli · Independent researcher · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X)

*For Zohre*

**Start with the [correction and probability-sensitive extension](Sharing-Revision.pdf).** This revision of 26 December 2026 updates the 24 December correction. Section 1 states which claims in the original manuscript of 20 December it supersedes.

## Correction to the original paper

The universal fractional-partition hypothesis FP is false. [Willy Nilsson, Theorem 19 and equation (15)](https://certxiv.org/pdf/certxiv:2612.00075v3.pdf) gives a network with three recipients and three helpers yielding four exact GHZ bits while the corresponding classical key capacity is 15/4. The quantum optimality claims that depended on FP are withdrawn. This correction leaves the classical key calculations unaffected. The no-relay deterministic price in original Theorem 5.3(c) is the zero-helper case of [Nilsson, Section 5](https://certxiv.org/pdf/certxiv:2612.00082v1.pdf).

The finite-metric argument in Proposition 1.1 uses Nilsson’s network and restricts relays to its six sites. It gives a strict gap from the Steiner price. The Euclidean question remains separate.

## What the cycle law covers

For a fixed cycle of recipients with Bell capacities $c_i$, the optimal asymptotic exponent for exact success at rate $R$ is
$[\sum_i (R-c_i)_+-R]_+$ up to the sum of the two smallest capacities. Beyond that cut exact success is impossible. A conditional squared-fidelity exponent allowance $\gamma$ replaces $R$ by $(R-\gamma)_+$. These limiting exponents agree for LOCC and separable instruments. Finite success probabilities can differ.

- For three sites both tradeoffs coincide with the flat Bell-link case of [Chuanyang Liu, alphaXiv v2, 22 December 2026](https://www.alphaxiv.org/abs/2612.heralding-ghz-distillation-coherent-labelsv2.pdf). Section 4.1 derives the equivalence from Theorem 3 and Sections 6.3–6.4, including the target rounding and success conventions. The metric triple price in Corollary 5.1 optimizes that boundary.
- [Yan Ru Pei, equation (5)](https://doi.org/10.5281/zenodo.24489254) gives the equal-link triangle converse. Theorem 2.1 aggregates the [Shekhar–Elkouss branch estimate](https://arxiv.org/abs/2611.37558v1) over successful outcomes for general recipient-bearing partitions.
- For cycles of length at least four, Section 3 combines spanning paths, coherent copying of edge labels within path blocks and a graph tensor subrank theorem. Section 5 gives an attempt price for a metric with a Hamiltonian cycle of shortest edges. It treats expected expenditure for eventual delivery separately.

## Manuscripts and verification

- [Current correction, 10 pages](Sharing-Revision.pdf) and [LaTeX source](Sharing-Revision.tex)
- [Companion archive](Sharing-Correction-and-Checks.zip) with sources, logs, finite checks and verification notes
- [Original paper, 49 pages](cost_of_sharing_a_bit.pdf) and [original supplement, 81 pages](cost_of_sharing_a_bit_supplementary.pdf), preserved byte-for-byte
- [SHA-256 checksums](SHA256SUMS)

The additional Lean module verifies the scalar comparison in Section 4.1 and the cyclic label counts. It passed strict compilation and kernel replay in Lean 4.34.1. The archive also preserves the 13 earlier Mathlib modules with their original logs. Those modules were checksum-verified for this revision. The full quantum protocols, limiting arguments, external theorems and metric reduction still rely on written proofs. Section 6 details the scope.

The typesetting source for the final 20 December manuscript has not been recovered. That manuscript has not undergone a complete re-audit. The previous Zenodo deposit was withdrawn. This is an unrefereed preprint.

## Authorship and assistance

The author contributed to problem selection, critical interrogation of intermediate arguments, and the direction of solution strategies.

The original manuscript acknowledges Claude (Anthropic) and Gemini (Google). OpenAI ChatGPT assisted the 24 December extension with mathematics, computation, formalization and drafting. Gemini assisted that edition with critique and research direction. OpenAI Codex assisted the 26 December revision with source comparisons, drafting and verification.

Copyright 2026 Ali Reza Motavalli. The manuscripts, source and accompanying verification material are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). External dependencies retain their own licenses.
