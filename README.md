# The cost of sharing a bit: mean width, the Held–Karp bound and spanning trees

Ali Reza Motavalli · Independent researcher · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X)

**Current manuscript: read the 24 December 2026 [correction and probability-sensitive extension](Sharing-Revision.pdf) before the original paper.** The original 20 December manuscript and its supplement are retained byte-for-byte as archival evidence, not silently replaced.

## Important correction

The universal fractional-partition hypothesis FP in the original is false. Nilsson's prior Bell-network counterexample invalidates the conclusions about quantum optimality resting on FP; Section 1 of the extension identifies the statements superseded. The original classical secret-key results are not thereby invalidated. The extension transfers the prior counterexample to show that deterministic quantum sharing with relays can cost strictly less than a Steiner tree in a genuine finite metric. This does **not** disprove Euclidean Steiner equality for three recipients or four coplanar recipients.

## New results

The extension proves the optimal asymptotic success exponent for a fixed weighted cycle with all sites recipients: for capacities $c_i$ and output rate $R$, it is $[∑_i(R-c_i)_+-R]_+$ if $R$ does not exceed the sum of the two smallest capacities, and infinity otherwise. The effective rate $(R-γ)_+$ also gives the probability-fidelity exponent for conditional squared fidelity decaying at rate $γ$. The asymptotic exponent agrees for LOCC and separable instruments, without claiming one-shot probability equality. The result yields exact no-relay attempt prices for metric triples and metrics admitting shortest-edge Hamiltonian cycles. Expected eventual delivery cost is distinguished from conditional attempt cost.

## Files and verification

- [Current correction and extension (9 pages)](Sharing-Revision.pdf) and [LaTeX source](Sharing-Revision.tex).
- [Reproducibility archive](Sharing-Correction-and-Checks.zip), including 13 independently compiled and native-replayed Lean modules, scope, exact sources and logs.
- [Original manuscript (49 pages)](cost_of_sharing_a_bit.pdf) and [original supplement (81 pages)](cost_of_sharing_a_bit_supplementary.pdf), retained unchanged.
- [SHA-256 manifest](SHA256SUMS).

The revised proof uses existing external quantum inequalities and monomial asymptotic subrank theorems, and written quantum implementation, asymptotic scheduling and finite metric reduction. Section 6 explicitly distinguishes these from the checked Lean results. The final corresponding source of the original manuscript has not been recovered; we do not claim the older shorter source is its exact source. The earlier manuscript has not been wholly re-audited.

The former Zenodo deposit was voluntarily withdrawn; GitHub is the current distribution source. This work is an unrefereed preprint.

## Author contribution and AI assistance

The author contributed to problem selection, critical interrogation of intermediate arguments and direction of solution strategies. The original manuscript acknowledges Claude (Anthropic) and Gemini (Google). OpenAI ChatGPT assisted the extension with mathematical development, formalization, computation and drafting; Google Gemini assisted mathematical critique and refinement of the research direction.

## Licence

Copyright 2026 Ali Reza Motavalli. Original papers and new correction, source and companion verification material are licensed CC BY 4.0; external dependencies retain their own licenses.
