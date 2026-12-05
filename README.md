# Supplementary Material for High-Rate Moore-Type QC-LDPC Codes

This repository accompanies *On the Minimum Distance of High-rate Moore-Type Quasi-Cyclic LDPC Codes*.

| File | Correspondence with the manuscript |
| --- | --- |
| [Algorithms 1 and 2](Supplementary_Material_Algorithms_1_and_2.pdf) | Section 4 of the supplement proves that Algorithm 1 covers every realizable matching configuration up to weight-preserving isomorphism. Section 5 proves Lemma 29, including fundamental-cycle consistency and the correctness of Algorithm 2. |
| [Supplement A — Proposition 27](Supplementary_Material_Proposition_27.pdf) | Gives the enumeration and isomorphism reductions for the seven matching configurations of weight-8 codewords. |
| [Supplement B — Theorem 32](Supplementary_Material_Theorem_32.pdf) | Derives the weight-8 codeword criteria for Cases II–VII. The manuscript proves Case I. |

The supplements use the manuscript's notation. Algorithms 1 and 2 apply for $2\le j'\le j<k$ over an odd prime modulus. Algorithm 2 tests exact realization of the level-0 partition and pairwise distinctness of the support columns. At higher levels, actual matching blocks may be unions of prescribed even blocks. Supplement A treats three retained block rows with $j\ge 3$. Supplement B specializes to $j=j'=3$.

The PDFs contain mathematical proofs and derivations. They do not include the Magma scripts or logs for the manuscript's numerical examples.
