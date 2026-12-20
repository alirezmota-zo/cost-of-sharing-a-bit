# The cost of sharing a bit: mean width, the Held–Karp bound and spanning trees

Ali Reza Motavalli, independent researcher, Melbourne, Australia. 20 December 2026.

## Files

| File | Contents |
| --- | --- |
| `cost_of_sharing_a_bit.pdf` | The paper (49 pages) |
| `cost_of_sharing_a_bit_supplementary.pdf` | Supplementary material (81 pages): README, all scripts, output logs and certificate files of the submission archive |

## Summary

Euclidean tensor geometry prices one bit shared among a finite set S of sites at the mean width W(S) of their convex hull. The paper determines what the bit costs when it is assembled from two-site wires, each charged its capacity times its length.

- **Postselected cost (SLOCC):** exactly half the Held–Karp bound, Net(S) = HK(S)/2, in every metric space; relays never help. In Euclidean space W(S) ≤ Net(S), with equality exactly for planar sets with no site in the interior of the hull.
- **Deterministic cost (LOCC), no relays:** the minimum spanning tree, given the tree-packing converse of three recent preprints.
- **With relays:** the deterministic cost lies between a Steiner partition bound and the Steiner tree. The partition bound falls below the tree at corners of up to 130.50° (proved in exact arithmetic) and equals it from 141.06°.
- **Key agreement:** the Steiner tree is the cheapest network per bit of secret key for three sites in any dimension and for four sites in the plane (Theorem 5.21). This boundary is sharp, also for LOCC and without hypothesis: for four sites in space (including the regular tetrahedron) and for the regular pentagon, a network with relays yields two shared bits per copy at a cost per bit below the Steiner tree.

## Status

Results are graded in Section 1.3 of the paper. Grade A results are proved in the paper from refereed results; Grade B results depend on unrefereed preprints (the tree-packing converse for LOCC) or on the OpenAI manuscript that introduces the mean-width price. The paper has not been peer reviewed.

## Use of AI tools

The paper was prepared with the assistance of Claude (Anthropic) and Gemini (Google), which were used to derive and check the results, to write the code and to draft the text; the proof of Theorem 5.21 was developed with Gemini. The author takes responsibility for the content.

## Licence

The paper and supplementary material are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0).
