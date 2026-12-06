# 2026-12-06 — Archive closeout

**Status:** Archived (read-only).

## Why this repository is archived

This repository was created in August 2026 to explore the completely-bounded (matrix-valued) analogue of Crouzeix's theorem at constant `2` and related multi-operator / joint spectral-set extensions. Between July and September 2026, the primary target and the abstract COR route used in `lean/CrouzeixCOR.lean` were resolved externally:

1. **Scalar Crouzeix (sharp constant `2`):** Settled independently by Shanmu Jin (*"The Numerical Range Is a 2-Spectral Set"*, July 2026) and Emiel Lorist & Felix Schwenninger (*"A solution to Crouzeix's conjecture"*, `arXiv:2608.03841`, August 2026).
2. **Complete / completely-bounded Crouzeix (sharp constant `2`):** Settled and machine-checked in Lean 4 by OpenAI (`openai/math`, *"A direct proof of the complete Crouzeix inequality"*, September 26, 2026; `preprints/A-direct-proof-of-the-complete-Crouzeix-inequality-September-26-2026/paper.pdf` and Lean modules `DirectCrouzeix.lean`, `CompleteCrouzeix.lean`, `CrouzeixHilbert.lean`), establishing the sharp constant `2` for matrix-valued polynomials across arbitrary finite dimensions and bounded operators on arbitrary complex Hilbert spaces. Independently, Per Åhag, Rafał Czyż, and Jani Virtanen (*"The Complete Crouzeix Conjecture in Dimension Three and the Clouâtre–Ostermann–Ransford conjecture"*, `arXiv:2608.27346`, August 2026) settled the complete Crouzeix conjecture for matrix order `≤ 3`.
3. **Scalar COR conjecture proved:** Cătălin Badea, Ryan O'Loughlin, and Jani Virtanen (*"On the abstract approach to spectral constants: a proof of the Clouâtre–Ostermann–Ransford conjecture"*, `arXiv:2609.03637`, September 2026) proved the scalar COR conjecture for homomorphisms into `B(H)` without requiring contractivity of `α`.
4. **Abstract complete COR disproved:** Åhag, Czyż, and Virtanen (`arXiv:2608.27346`) proved the `Q`-algebra case up to dimension `3`, but **disproved** the complete COR conjecture for general operator algebras via an explicit 3-dimensional counterexample with target matrix order `2`. Consequently, the abstract complete COR 1.1(ii) route sketched in `lean/CrouzeixCOR.lean` is not a viable proof path for general operator algebras.

## Remaining open directions (not pursued here)

- **Multi-operator / joint spectral-set constants** (Problem #2 in `docs/open-problems.md`) and **dimension- or non-normality-dependent constants `< 2`** (Problem #3) remain open in the literature.
- These are actively studied elsewhere and are not pursued in this repository due to compute constraints and limited practical urgency for the AppSprout CEMs: the imported Torquon-GB stiffness matrices and Hygra Jacobians in `experiments/2026-08-16-imported/` are nearly normal with maximum observed ratio `1.0002`.

## What remains useful in this archive

- **CEM citation handoff:** `docs/cem-relevance.md` documents how AppSprout CEM pipelines may cite the now-settled scalar and complete (matrix-valued / MIMO) Crouzeix constant `2`, including guidance on when constant `2` adds value (non-normal operators and `‖ΔA‖ ≤ δ` tolerance envelopes via outer supporting-half-plane polygons) versus normal/symmetric operators (spectral theorem constant `1`).
- **Numerical scout & regression harness:** `numerical/` preserves the Johnson supporting-line boundary sampler, synthetic/imported ensembles, and regression tests.
- **Lean 4 warm-up lemmas:** `lean/` preserves elementary verified results (`NilpotentShift.lean`, `NilpotentShift3.lean` upper inclusion, and `COR.cor_quartic_bound`) alongside annotated historical `sorry` stubs.
