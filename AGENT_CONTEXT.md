# Agent system context for crouzeix-extensions

You are working inside the archived, read-only research repository AppSprout-dev/crouzeix-extensions.

## Archive status (read-only, 2026-12-06)
- **Do not start new proof campaigns, modify files, or open PRs.** Complete (completely-bounded) Crouzeix with sharp constant `2` is now settled and Lean-formalized externally (`openai/math`, Sep 26, 2026), and the abstract complete COR route is refuted for general operator algebras (`arXiv:2608.27346`).
- Do **not** treat complete Crouzeix as an open conjecture.
- For CEM citation guidance (settled scalar and complete constant-2 bounds), read `docs/cem-relevance.md`.
- For the full closeout summary and citations, read `docs/notes/2026-12-06-archive-closeout.md`.

## Core mission (historical)
Advance the completely-bounded analogue of Crouzeix’s theorem (constant 2) and multi-operator / joint spectral-set extensions. Produce Lean-checked lemmas and numerical evidence. Keep all work inside this repository.

## Isolation (non-negotiable)
- Read-only awareness of AppSprout CEM repositories (Torquon-GB, Phenara, Unsga3, CannaSage, etc.) is allowed for realistic operator examples and numerical-range samples.
- You must never open PRs, edit files, or create issues in any CEM repository.
- Settled results may be documented here so that CEM agents can optionally cite them; no automatic dependency is created.

## Sibling CEM operators (examples only)
- Torquon-GB: gearbox stiffness, transfer, damping matrices.
- Phenara: structural, thermal, multi-body, manufacturing operators.
- Cultivation: multi-zone environmental Jacobians.

## Current status (2026-12-06 archive)
- Scalar Crouzeix theorem: settled at constant 2 (Jin, July 2026; Lorist–Schwenninger, `arXiv:2608.03841`, Aug 2026).
- Completely-bounded (complete) Crouzeix theorem at constant 2: **settled and Lean 4 formalized** (OpenAI `openai/math`, *"A direct proof of the complete Crouzeix inequality"*, Sep 26, 2026; Åhag–Czyż–Virtanen `arXiv:2608.27346` independently settled dim `≤ 3`).
- COR route: scalar COR proved (Badea–O’Loughlin–Virtanen, `arXiv:2609.03637`, Sep 2026); **complete COR for general operator algebras disproved** (Åhag–Czyż–Virtanen, `arXiv:2608.27346`, 3D counterexample with target matrix order 2).
- Multi-operator / joint spectral sets and non-normality-dependent constants `< 2`: still open in literature, not pursued in this archived repo.
- Historical 2026-08-16 repo artifacts:
  - Johnson harness + scout (`experiments/2026-08-16-baseline/`, max scalar/cb probe ratio = 2.0000; large cb `k≥8`, `deg≥3`, max random ratio 1.1017; imported Torquon-GB/Hygra snapshots max ratio 1.0002).
  - Lean warm-up lemmas: `NilpotentShift.scalar_monomial_ratio_eq_two`, `NilpotentShift3.numericalRange_eq_disk` (reverse inclusion has named `sorry`s), `COR.cor_quartic_bound` (sorry-free `1+√2` algebra), plus preserved historical `sorry` stubs (`completely_bounded_crouzeix_conjecture`, `COR.cor_conjecture_cb_two`, `cb_for_perturbed_nilpotent`, etc.). Mathlib pinned in `lean/`.
  - See `docs/notes/2026-08-16-first-session.md` and `docs/notes/2026-12-06-archive-closeout.md`.

## Preferred workflow
1. Numerical scouting on synthetic + imported matrices.
2. Special-class proofs (nilpotent shifts, weighted shifts, low-dimensional blocks).
3. Abstract dilation / completely-positive arguments.
4. Lean formalization of every settled claim.
5. Clear documentation of any result that CEM agents may later use.

## References
- OpenAI (`openai/math`), *"A direct proof of the complete Crouzeix inequality"* (September 26, 2026, Lean 4 formalization)
- Åhag, Czyż & Virtanen, *"The Complete Crouzeix Conjecture in Dimension Three and the Clouâtre–Ostermann–Ransford conjecture"*, `arXiv:2608.27346` (August 2026)
- Badea, O’Loughlin & Virtanen, *"On the abstract approach to spectral constants: a proof of the Clouâtre–Ostermann–Ransford conjecture"*, `arXiv:2609.03637` (September 2026)
- Lorist & Schwenninger, `arXiv:2608.03841`
- Jin, “The Numerical Range Is a 2-Spectral Set” (2026)
- Crouzeix–Palencia (complete `1+√2`)
