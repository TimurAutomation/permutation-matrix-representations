# Permutation Matrix Representations over Fields and Abelian Groups

Timur Bakhodirkhodzhaev · [ORCID](https://orcid.org/0009-0009-0068-8582) · 16 December 2026

**Version 1.0.2.** [Version DOI: 10.5281/zenodo.25299623](https://doi.org/10.5281/zenodo.25299623). Previous published version: [v1.0.1](https://doi.org/10.5281/zenodo.25259036).

## Abstract

We investigate the minimum number of distinct permutation matrices needed in an additive representation of a semi-magic square over an abelian group. We count the second support layer for every common sum and matrix order, and determine the complete distribution at order three. Over the additive group of the field of four elements, we establish exact maximum support for the even and large odd ranges, leaving six odd intervals unresolved. We prove the sharp order-four threshold for preservation of individual support under group inclusion, and an all-order stochastic sandwich for finite abelian extensions. These statements distinguish distribution, maximum support, and pointwise invariance. For the five-element field, we give an all-order upper bound, exact order-five values, sharp bounds for restricted families, and a sparse-core reduction. We also give the exact order-four group saturation threshold, the extension-field profile, and the extent of the finite classification. Exact computations are specified where they are essential to a proof; no general finite diameter formula is asserted.

**Keywords:** semi-magic matrices; permutation matrices; finite fields; finite abelian groups; support; diameter.

## Main results

The following statement guide distinguishes exact theorems, exact restricted domains, numerical bounds, and open problems. It is not a substitute for the full manuscript.

### 1. Two-term support at a prescribed sum

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=4).

For every positive matrix order $n$ and finite abelian coefficient group $G$, let $q=|G|$, $\tau=|G[2]|-1$, and $r_s=|\{a\in G:2a=s\}|$ for $s\ne0$. Let $B_n=n!(n!-1)$; let $d_m$ count derangements on $m$ elements and $t_m$ count simple bipartite 2-regular graphs on two fixed labeled sets of size $m$. Define

$$D_n=\sum_{m=2}^n\binom{n}{m}^2m!d_m,\qquad T_n=\sum_{m=2}^n\binom{n}{m}^2t_m,$$

$$V_n=\sum_{m=2}^n\binom{n}{m}^2t_m(n-m)!.$$

Empty sums are zero.

$$N_2(n,G;0)=\frac{q-1-\tau}{2}D_n+\tau T_n.$$

$$N_2(n,G;s)=\frac{q-2-r_s}{2}B_n+r_sV_n,\quad s\ne0.$$

These are exact counts of distinct matrices at minimum support two, not numbers of representations. At fixed $q$, the zero-sum count decreases strictly with $\tau$ for $n\ge4$. For nonzero $s$, the count decreases strictly with $r_s$ for $n\ge4$. The aggregate count is independent of group structure for $n\le5$ and increases strictly with $\tau$ for $n\ge6$ (Corollary 4). [Matching definitions](Article.en.pdf#page=3); [dependence on group structure](Article.en.pdf#page=5).

### 2. Complete distribution at order three

For $n=3$ and finite abelian $G$ of order $q$, summing over the common sums, the support distribution depends only on $q$. For $1\le m\le6$,

$$\#\{A:\beta_G(A)\ge6-m\}=\frac{6!}{q}[x^6]\left(\sum_{j=0}^m\frac{x^j}{j!}\right)^q.$$

The maximum minimum support is $6-\lceil6/q\rceil$.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=6).

### 3. Exact diameter ranges over the additive group of F4

For the additive group of $\mathbb F_4$, at $n=1,2,3,4,5$, the maxima are $1,2,4,6,8$, respectively. For larger orders,

$$M(2L)=3L+1\quad(L\ge3),\qquad M(2L+1)=3L+3\quad(L\ge9).$$

For $3\le L\le8$, the proven interval is $[3L+2,3L+3]$. Thus the six remaining odd orders are 7, 9, 11, 13, 15, and 17. The general upper and lower bounds do not close these six cases.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=7).

### 4. Order seven, centered rank at most three

For a semi-magic square of order seven with common sum $s$, set $B=A-sJ$. Among matrices with $\operatorname{rank}_{\mathbb F_4}B\le3$, the maximum minimum support is exactly 11, over all common sums combined. The unrestricted order-seven maximum remains in $[11,12]$.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=28).

### 5. Universal support preservation through order four

For every injective homomorphism $\iota:H\to G$ of abelian groups and every semi-magic square $A$ over $H$ of order $n\le4$,

$$\beta_H(A)=\beta_G(\iota A).$$

This is pointwise preservation of minimum support, not only equality of maxima.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=17).

### 6. Counterexample at every larger order

For every $n\ge5$, there is an inclusion $H=C_2\times C_3^8\hookrightarrow G=C_4\times C_3^8$ and a semi-magic square with

$$\beta_H(A)=9,\qquad \beta_G(\iota A)=8.$$

Together with the preceding result this gives the exact threshold for universal pointwise preservation.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=18).

### 7. Stochastic bounds under finite extensions

For an exact sequence $0\to K\to G\to H\to0$ of finite abelian groups, there is a coupling with independent $X_H,X_K$ satisfying

$$X_H\le X_G\le X_H+X_K$$

almost surely. Here $X_G$ is the minimum support of a uniformly chosen semi-magic square of fixed order $n$ over $G$; $X_H$ and $X_K$ have the corresponding uniform marginal distributions. In particular, $M_H(n)\le M_G(n)\le\min\{(n-1)^2+1,M_H(n)+M_K(n)\}$. The finite-group diameter is monotone under subgroup inclusion despite failure of pointwise invariance.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=19).

### 8. Strict lower bounds in three residue classes

For the additive cyclic group of order five, the manuscript proves

$$M_{C_5,s}(5k+2)\ge8k+4\quad(k\ge2,\ s\ne0),$$
$$M_{C_5,s}(5k+3)\ge8k+6\quad(k\ge10,\ s\ne0),$$
$$M_{C_5,0}(5k+4)\ge8k+7\quad(k\ge1).$$

These bounds transfer to the unrestricted maximum over finite abelian groups whose orders are divisible by five.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=20).

### 9. Exact order five and the general upper envelope

Let $d$ be the maximum number of nonzero entries on a row or column and write $d=5k+r$, $0\le r<5$. For common sum $s$,

$$\beta_{\mathbb F_5}(A)\le8k+c_r+[s\ne0],\qquad (c_0,c_1,c_2,c_3,c_4)=(8,8,10,12,14).$$

The displayed bound also gives the order-based envelope because it is nondecreasing in $d\le n$. At order five, the maximum equals eight at every common sum. At order $5k$ with $k\ge1$ and common sum zero, the unrestricted maximum lies in $[8k,8k+8]$. The general maximum remains open.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=22).

### 10. Affine-line families

For zero-margin rectangles with both dimensions multiples of five and rows lying on an affine line, the occurrence lift has each nonzero label's row margin $2C/5$ and column margin $2R/5$. The construction also glues compatible zero-margin row blocks.

In the corresponding square family of order $5k$, the exact maximum is $8k$. This equality is restricted to that family.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=25).

### 11. Rank-two rectangles and a single residual block

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=29).

Every zero-margin $5\times5l$ rectangle over $\mathbb F_5$ of rank at most two, and its transpose, has a balanced lift with each nonzero coefficient occurring $2l$ times per row and twice per column (for the untransposed rectangle, $l\ge1$). Arbitrary zero-margin rank-two squares of order $5k$ reduce to at most one unresolved $10\times10$ tile after gluing the solved rectangles. A balanced lift of that tile suffices for the bound $8k$; failure of this sufficient construction would not prove a lower bound.

The additional class of rank-at-most-two $10\times5l$ rectangles with four distinct row words of multiplicities $(4,4,1,1)$ has a balanced lift with row degree $2l$ and column degree four for each nonzero coefficient. The ten-by-ten step covers 3,865,500 relative word/type pairs.

The finite absorption test succeeds in 217,726 of 228,240 specified ten-word/quintet cases. The 10,514 failures concern only this partition criterion; these counts are not a proof percentage for the unrestricted problem. [Additional class and absorption](Article.en.pdf#page=30).

### 12. Sparse physical core and cut law

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=30).

For a zero-margin square over an odd finite abelian group of order $q$ with $n=qk$, the palette polytope has an extreme point whose fractional-cell graph has at most $(q-1)(2n-1)$ edges. For $\mathbb F_5$, this is $8n-4$. In each component, the sum of the positive-palette counts minus one per edge is bounded by $(q-1)(|V|-1)$.

For any odd prime field, the two-label palette differences form an integer basis of the weighted-zero lattice specified in Section 7.3. A bridge, a two-edge cut with distinct labels, and a label appearing only once on a cut of at most two labels are excluded in the fractional core. Over $\mathbb F_5$, integral signed count data satisfying the stated congruences and admitting a fractional palette assignment admit an integral assignment on that cut. The certificate covers 11,040 bases and 400 nonzero remainder points. Individual cut realizability does not establish a simultaneous integral completion of the core. [Two-label restriction and signed-cut normality](Article.en.pdf#page=31).

### 13. Uniform saturation and exact order-four threshold

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=26).

Put $D=(n-1)^2+1$ for $n\ge2$. Every finite abelian group with $|G|\ge\max\{2,\binom{n!}{D-1}\}$ has $M_G(n)=D$.

At order four the exact uniform threshold is 170: every finite abelian group of order at least 170 has maximum ten, whereas $M_{C_{13}^2}(4)=9$. In the finite catalogue below 170, 256 of 324 isomorphism types are exact, and the remaining 68 have interval $[9,10]$. The first version classified 250 types exactly. The revised catalogue includes the exact value $M_{C_4\times C_{12}}(4)=9$, with full finite-domain replays in the revision evidence.

[Catalogue coverage and the exact C4 x C12 proof](Article.en.pdf#page=28).

### 14. Exact profile for extension fields at order four

For additive $\mathbb F_{p^r}$ with $r\ge2$, the complete order-four profile is:

| p / r | 2 | 3 | 4 | 5 | 6 | ≥7 |
|---|---:|---:|---:|---:|---:|---:|
| 2 | 6 | 7 | 8 | 9 | 9 | 10 |
| 3 | 8 | 9 | 9 | 10 | 10 | 10 |
| 5 | 9 | 9 | 10 | 10 | 10 | 10 |
| 7 | 9 | 10 | 10 | 10 | 10 | 10 |
| 11, 13 | 9 | 10 | 10 | 10 | 10 | 10 |
| ≥17 | 10 | 10 | 10 | 10 | 10 | 10 |

This is an exact profile at matrix order four, not a classification for arbitrary matrix order.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=32).

### 15. Height of an integer support-ten square

For signed integer semi-magic squares of order four, define height $H=\max_{ij}|a_{ij}|$. A verified support-ten example exists at height 48. The global minimum height is not established. The repeated-line subclass has exact minimum 48. A support-ten square of height at most $H$, $H\ge3$, cannot have all row-pair and column-pair sup distances at least $2H-2$.

At height 47 the reported search excludes 4,630 of 5,752 sign/sum classes by primary and transported exclusions. That is a research-status count rather than a full independent replay or a global lower bound.

[Full proof or scoped statement in the manuscript](Article.en.pdf#page=32).

## Scope and reproducibility

The paper combines analytic arguments with finite computational certificates. No unrestricted optimum is claimed for the six remaining F4 sizes, the general F5 problem, or the integer height problem. This work was carried out with substantial assistance from GPT-6.2.

## Files

- [Article (PDF)](Article.en.pdf)
- [LaTeX source](Article.en.tex)
- Computational evidence and supplementary arguments: Proof-materials.zip, distributed as a [release asset](https://github.com/TimurAutomation/permutation-matrix-representations/releases).

The release also includes Catalogue-revision-evidence.zip, with the original v1.0.0 companion unchanged. See [the first version](https://doi.org/10.5281/zenodo.25115549) for its immutable record. The archives contain reproduction instructions and SHA-256 checksums. The article gives the mathematical arguments; the companion archive supplies the computational evidence and supplementary arguments.

## Citation and rights

See [CITATION.cff](CITATION.cff), [citation.bib](citation.bib) and [LICENSE.md](LICENSE.md) for citation, rights and attribution.
