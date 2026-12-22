# FORM-20821 — Complete Resolution of Open Problem 11.11 (Relative Purity in Triangulated Categories)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5011](https://img.shields.io/badge/unsolved--science-PR%20%235011-purple)](https://github.com/Okidoki9903/unsolved-science/pull/5011) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25543180.svg)](https://doi.org/10.5281/zenodo.25543180)

## Target Problem

- **Source:** R. J. Pandey & A. K. Pandey, *"Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems"*, *Scholars Journal of Physics, Mathematics and Statistics* 13(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002`.
- **Open Problem 11.11 (Section 11, p. 345–346):**
  > Let $\mathsf{T}$ be a compactly generated triangulated category and $\mathcal{G}$ a set of compact objects. Call a triangle $\mathcal{G}$-pure if the restricted Yoneda functor to modules over $\mathcal{G}$ sends it to a short exact sequence. Describe the $\mathcal{G}$-pure-injective objects, the $\mathcal{G}$-definable subcategories, and the definable functors that preserve $\mathcal{G}$-purity.

## Summary of Main Results

We completely resolve all three parts of Problem 11.11, establishing exact characterizations together with sharp obstructions separating the relative theory from Krause's absolute theory ($\mathcal{G} = \mathsf{T}^c$):

1. **$\mathcal{G}$-Purity and $\mathcal{G}$-Phantom Morphisms (`gpure_iff_phantom`, `gpure_iff_phantom_shift_closed`, `gpure_antitone`):**
   - A distinguished triangle $X \xrightarrow{f} Y \xrightarrow{g} Z \xrightarrow{h} \Sigma X$ is $\mathcal{G}$-pure iff $h$ is $(\mathcal{G} \cup \Sigma\mathcal{G})$-phantom.
   - When $\mathcal{G}$ is suspension-closed ($\Sigma^{\pm 1}\mathcal{G} = \mathcal{G}$), $\mathcal{G}$-purity is equivalent to $h$ being $\mathcal{G}$-phantom, to $`y_{\mathcal{G}}(f)`$ being a monomorphism, and to $`y_{\mathcal{G}}(g)`$ being an epimorphism.

2. **Part 1 — $\mathcal{G}$-Pure-Injective Objects (`yG_brown_iso`, `splitting_gpure_inj_char_general`, `gpure_inj_char_shift_closed`, `brown_G_iso_brown_C_right_kan`, `non_shift_closed_separation`):**
   - Via the Brown representability functor $`B_{\mathcal{G}} : \operatorname{Inj}(\operatorname{Mod}(\mathcal{G})) \to \mathsf{T}`$, the counit $`\varepsilon_I : y_{\mathcal{G}}(B_{\mathcal{G}}(I)) \xrightarrow{\sim} I`$ is always an isomorphism.
   - For **arbitrary** (not necessarily suspension-closed) $\mathcal{G}$, an object $E \in \mathsf{T}$ is splitting $\mathcal{G}$-pure-injective iff $E$ is a direct summand of $`B_{\mathcal{G}}(I_0) \oplus \Sigma^{-1} B_{\mathcal{G}}(I_1)`$ for injectives $`I_0, I_1 \in \operatorname{Inj}(\operatorname{Mod}(\mathcal{G}))`$.
   - **Sharp separation when $\mathcal{G}$ is not suspension-closed:** Splitting $\mathcal{G}$-pure-injectivity strictly differs from Hom-exact $\mathcal{G}$-pure-injectivity, and $`y_{\mathcal{G}}`$ is not conservative on splitting $\mathcal{G}$-pure-injectives (realized by $`E = \Sigma^{-1} B_{\mathcal{G}}(I)`$ in $`D(\mathbb{F}_2)`$ with $`\mathcal{G} = \{\mathbb{F}_2[0]\}`$, $`I = \mathbb{F}_2`$, or in $D(\mathbb{Z})$ with $\mathcal{G} = \{\mathbb{Z}[0]\}$, $I = \mathbb{Q}$).
   - For **suspension-closed** $\mathcal{G}$, splitting $\mathcal{G}$-pure-injectivity, Hom-exact $\mathcal{G}$-pure-injectivity, and $`E \cong B_{\mathcal{G}}(I)`$ ($I \in \operatorname{Inj}(\operatorname{Mod}(\mathcal{G}))$) are all equivalent; moreover $`B_{\mathcal{G}}(I) \cong B_{\mathsf{T}^c}(R_{\mathcal{G}}(I))`$ via the right Kan extension $`R_{\mathcal{G}} \dashv \operatorname{res}_{\mathcal{G}}`$, identifying $`\operatorname{Pinj}_{\mathcal{G}}(\mathsf{T}) \subseteq \operatorname{Pinj}(\mathsf{T})`$ with the $`\ker(\operatorname{res}_{\mathcal{G}})`$-torsion-free injectives (closed subset $`V(\mathcal{S}_{\mathcal{G}}) \subseteq \operatorname{Zg}(\mathsf{T})`$).

3. **Part 2 — $\mathcal{G}$-Definable Subcategories (`gdefinable_contains_perp`, `gdefinable_closed_under_giso`, `gdefinable_hull_closed_iff_cogenerated`, `gdefinable_zero_gpure_inj_obstruction`):**
   - For suspension-closed $\mathcal{G}$, every $\mathcal{G}$-definable subcategory $\mathcal{D} \subseteq \mathsf{T}$ contains $\mathcal{G}^\perp$ and is saturated under $\mathcal{G}$-isomorphisms ($`y_{\mathcal{G}}(f)`$ iso $\implies (X \in \mathcal{D} \leftrightarrow Y \in \mathcal{D})$).
   - **Sharp obstruction (failure of the absolute Ziegler-hull theorem):** Unlike the absolute case $\mathcal{G} = \mathsf{T}^c$, a $\mathcal{G}$-definable subcategory need **not** be closed under $\mathcal{G}$-pure-injective hulls and is **not** determined by its $\mathcal{G}$-pure-injective objects. In $D(\mathbb{Z})$ with $\mathcal{G} = \{\mathbb{Z}[n] : n \in \mathbb{Z}\}$, the subcategory $`\mathcal{D}_2 = \{X : 2 \cdot H^*(X) = 0\}`$ is $\mathcal{G}$-definable, contains $\mathbb{Z}/2\mathbb{Z}[0] \ne 0$, and yet $`\mathcal{D}_2 \cap \operatorname{Pinj}_{\mathcal{G}}(D(\mathbb{Z})) = \{0\}`$.
   - **Exact recovery:** A $\mathcal{G}$-definable subcategory $\mathcal{D}$ is closed under $\mathcal{G}$-pure-injective hulls iff it is cogenerated by $`\mathcal{D} \cap \operatorname{Pinj}_{\mathcal{G}}(\mathsf{T})`$.

4. **Part 3 — Definable Functors Preserving $\mathcal{G}$-Purity (`definable_functor_preserves_gpurity_equiv`) & Koszul/RD-Purity (`koszul_gpurity_iff_rd_purity`):**
   - For a definable triangulated functor $F : \mathsf{T} \to \mathsf{U}$ with induced exact functor $\widehat{F} : \operatorname{Mod}(\mathsf{T}^c) \to \operatorname{Mod}(\mathsf{U}^c)$, preserving $(\mathcal{G}, \mathcal{H})$-purity is equivalent to sending $\mathcal{G}$-phantom morphisms to $\mathcal{H}$-phantom morphisms; this implies $`\operatorname{res}_{\mathcal{H}} \circ \widehat{F}`$ annihilates the Serre subcategory $`\mathcal{S}_{\mathcal{G}}`$ of coherent functors vanishing on $\mathcal{G}$; conversely, factorization through $`\operatorname{res}_{\mathcal{G}}`$ via an exact functor $\overline{F} : \operatorname{Mod}(\mathcal{G}) \to \operatorname{Mod}(\mathcal{H})$ implies preservation of $(\mathcal{G}, \mathcal{H})$-purity.
   - For any commutative ring $R$ and short exact sequence $0 \to A \to B \to C \to 0$ of $R$-modules, Koszul-purity relative to $\operatorname{cone}(r : R \to R)$ holds iff the sequence is RD-pure ($f(A) \cap rB = r f(A)$ for all $r \in R$).

## Verification

- **Lean 4:** Standalone pure `Init`-only Lean 4 (`leanprover/lean4:v4.36.0`, zero external imports, zero custom axioms, zero proof gaps). All 18 verified theorems use only `[propext, Quot.sound]` (not even `Classical.choice`).
- **Run full verification:**
  ```bash
  python verify_all.py
  ```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25543180](https://doi.org/10.5281/zenodo.25543180)
- **Concept DOI (all versions):** [10.5281/zenodo.25543179](https://doi.org/10.5281/zenodo.25543179)
- **Zenodo Record:** https://zenodo.org/record/25543180
