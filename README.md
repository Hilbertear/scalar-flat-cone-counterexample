# Logarithmic Convergence at the Vertex of a Scalar-Flat Kähler Cone

**Wenjiong Guo (Fudan University)** · Preprint · **v1** · Manuscript dated 20 December 2026

[Read the paper (PDF, 14 pages)](scalar_flat_cone_counterexample.pdf) · [Release v1](https://github.com/Hilbertear/scalar-flat-cone-counterexample/releases/tag/v1) · [BibTeX](citation.bib)

> **当前版本 v1 · Current version v1**  
> 本文为 AI 初稿。文中给出的反例及其证明尚未经过独立核验或同行评审。  
> This is an AI-generated draft. The proposed counterexample and proof have not been independently verified or peer reviewed.

**GitHub 论文版本说明 · Version guide for papers on GitHub**

| 版本 | 中文 | English |
| --- | --- | --- |
| **v1** | 初稿，通常由 AI 直接生成。 | An initial draft, typically generated directly by AI. |
| **v2** | 作者初步通读后，与 AI 共同修订的版本。 | The author has given the draft an initial read-through and revised it in collaboration with AI. |
| **v3** | 作者充分理解全文的思路与证明后，亲自写成的版本。 | The author has fully understood the ideas and proofs and written the paper in their own words. |

这些标记仅适用于我在 GitHub 上明确标注版本的论文，说明作者参与写作和理解论证的程度。同行评审状态和 arXiv 版本号另计。

These labels apply only to papers I explicitly mark on GitHub. They describe my involvement in writing the paper and my understanding of its arguments. Peer review status and arXiv version numbers are separate.

## The question

[Chen, Hein and Mc Gowan, Section 4, Problem 5](https://arxiv.org/pdf/2608.23772v1#page=23) ask whether [Klemmensen’s estimate](https://arxiv.org/abs/2502.02361) still holds if the reference Kähler cone is only scalar-flat. The estimate in [Theorem 9 of their notes](https://arxiv.org/pdf/2608.23772v1#page=18) gives convergence at a positive power of the radius after a holomorphic automorphism preserving the Euler field.

## Proposed counterexample

**Theorem 1.1** describes a scalar-flat Kähler cone of complex dimension nine with smooth compact simply connected link. A smooth scalar-flat Kähler metric on the punctured ball is uniformly equivalent to the reference metric. The draft derives the following two-sided bound on every sufficiently small sphere.

$$
\frac{c}{|\log r|}\ \le\
\sup_{S_r} |\omega-\omega_0|_{\omega_0}
\ \le\ \frac{C}{|\log r|}.
$$

The error tends to zero more slowly than any positive power of the radius. An automorphism preserving the Euler field commutes with dilations. If it gave a power rate, it would preserve the limiting cone metric and hence the supremum on every sphere.

This is a local question about the rate. The reference cone has nonzero real first Chern class. The construction does not address global Liouville rigidity or the case where a nowhere vanishing holomorphic volume form is required.

## Reading the proof

- **Sections 1–2** explain why a periodic perturbation is excluded and why a decaying oscillation can survive.
- **Section 3 and Appendix A** use a surface with two independently adjustable necks to realize frequencies in the ratio $1:2$. The graph gives the limiting spectrum. A degree argument is needed for the exact frequencies.
- **Section 4** computes the two quadratic interactions. Equation (4.5) identifies a strictly negative mean term.
- **Sections 5–6** correct a finite expansion to a solution and recover the lower bound from the average vertical metric coefficient.

## Citation and disclosure

Please cite **Wenjiong Guo**, *Logarithmic Convergence at the Vertex of a Scalar-Flat Kähler Cone*, preprint, v1 (2026). See [BibTeX](citation.bib) and [CITATION.cff](CITATION.cff).

The manuscript discloses ChatGPT’s role in developing the construction, searching the literature, carrying out calculations, checking arguments and drafting the paper.
