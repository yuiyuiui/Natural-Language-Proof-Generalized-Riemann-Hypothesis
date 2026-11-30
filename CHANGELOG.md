# Changelog

## 337-page manuscript (2026-11-30)

Changes relative to the 331-page manuscript at `4ea3ce7`.

### Responses to Professor Baiying Liu's review

1. **§7.4.** Rework the finite-support and orbit-truncation arguments using the graded lattices, their intersections with the string, and their projections onto it. Compute the exceptional middle line at $N$ and derive the denominator bound.
2. **§7.6.** Prove that the integral Levi action and its inverse preserve the glued lattice at $N$. Check the induced action on the finite sum, including its stabilizer weights.
3. **Appendix B.14.5, Lemma B.6.** Prove the covering bound for the relevant subgroup in its own Haar measure. Use ambient Euclidean volume for the packing count.
4. **Appendix B.14.5, Lemma B.6.** Give the Sobolev iteration one real coordinate at a time, bounding each derivative loss and tracking the constants through the final square-integral estimate.
5. **§11.11, Lemma 11.9.** Write the coset identity for the full-level and restricted kernels. Account for the same index factor in the integrals and compact volumes, and retain the reciprocal stabilizer weight for each class.
6. **§11.16.** Correct the Euclidean length of the identity last column across the $f$ archimedean places from $1$ to $\sqrt f$. Recompute column separation and the error from the shell sum.
7. **Appendix D.2.** Use $u^\sharp=1$ and the common-kernel identity to derive the divisibility required for the crystalline divided difference. Use consistent notation for $\delta$, $\mu_\epsilon$, and $\mathcal E$.

### Further mathematical corrections

A fresh mathematical review covered all 29 TeX files. The review and its follow-up checks yielded these additional corrections.

- **§8.1 (B-01).** Evaluate the short columns at $\bar\tau(v_j)$ in place of $\tau(v_j)$ to agree with the finite-lattice transport of §8.4. Recheck that Propositions 3.2 and 3.3 use the same short family.
- **§7.2 (B-02).** Correct the discrete-series projection identity to $E\ast\delta_g\ast E=\langle e,\pi(g)e\rangle E$. Recheck the forward and reverse theta integrals and equations (25)–(26).
- **§7.5 (B-03).** Compute the actions of $TT^*$ and $(T')^*T'$ on the middle string. Each shifts one position along the string and lowers the grade by two. Their equality gives the required phase cancellation.
- **Appendix B.9 (C-01).** State the hypotheses $K_1\subseteq Z\subseteq K$ and $K_1Z=Z$ for equation (125), and derive the Haar mass of the corresponding unipotent coset.
- **Appendix D.2 (C-02).** State the common-correction lemma for $f\in\mathfrak{S}\cap I_{1,i}^{[q]}$. Check that the outputs in both scalar recursions belong to $\mathfrak{S}$.

### Exposition and reproducibility

- Make 36 local prose edits across 10 source files, removing redundancy and improving the English while preserving the mathematical content.
- Rebuild the 337-page PDF from clean sources. The two builds agree byte for byte and finish with no errors, unresolved references or citations, overfull boxes, or missing glyphs. All 109 table-of-contents entries agree with their headings and link destinations.

## 331-page manuscript (`4ea3ce7`)

Changes relative to the 322-page manuscript at `163ad1f`. Equation numbers (67) and (119) refer to that edition.

- **§11.11.** Replace the determinant of a product of differently sized matrices with $\det(\delta_h^{-1})\det(\delta_L)$ at each embedding, by exhibiting both block actions on the square stacked matrix. [Issue #4](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/issues/4)
- **Final branching count.** Use the target cutoff $\dim Y_m=n_m-1$ and show that the full-height multiplicity on $Y_m$ is zero.
- **Equation (119).** Place $(bB_0^2)^3$ inside the product over embeddings, giving the total factor $(bB_0^2)^{3f}$.
- **Equation (67).** Construct the integral test forms on the original receiver lattice, prove split-place orthogonality, and obtain the required line test by an unnormalized sum of central translates.
- **First descent.** Prove principal-level invariance and commutation with the marked projector before applying the Gram identity on the good subspace.
- **Appendix E.3.** Derive the local losses for the row and character blocks at their respective coefficient moduli and sum the local degrees in the valuation bound.
- **§9 and Appendix E.2.** Specify the local Selmer conditions, prove the uniform odd-cocycle bound, and detail reciprocity at the ordered auxiliary primes, including the small-prime cases.
- **§11.** Complete the finite Fourier matching and the passage to global theta exchange. Give the exact support and convergence conditions and extend descent from the highest Weyl vector to arbitrary Schwartz tests.
- **Appendix B.** Complete the single-link second moment with the finite counting and measure factors, the real Bessel bounds, and the shell sum.
- **Appendix D.2.** Prove the filtration-preserving integral retraction, distinguish the absolute and one-sided Hodge-jump bounds, and check all four finite-modulus cup estimates at a common modulus.

The revised steps and their use in the covolume comparison were independently rechecked.
