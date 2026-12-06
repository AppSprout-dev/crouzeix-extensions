# crouzeix-extensions

> **Archived (2026-12-06 — read-only):** The primary open target of this repository — the completely-bounded (matrix-valued) Crouzeix inequality at constant `2` — was proved and Lean-formalized externally in September 2026, and the abstract complete COR route was refuted for general operator algebras. See [`docs/notes/2026-12-06-archive-closeout.md`](docs/notes/2026-12-06-archive-closeout.md) for the closeout summary and [`docs/cem-relevance.md`](docs/cem-relevance.md) for read-only CEM citation guidance.

Isolated research repository for the completely-bounded analogue of Crouzeix’s theorem and multi-operator / joint spectral-set extensions.

**Status (Archived — December 2026)**  
Both the **scalar** and **completely-bounded (complete / matrix-valued)** Crouzeix inequalities are now settled with sharp constant `2`: for any bounded Hilbert-space operator \(A\) and any matrix-valued polynomial or analytic \(F\) near the closure of the numerical range \(W(A)\),
\[
\|F(A)\| \le 2 \sup_{z \in W(A)} \|F(z)\|.
\]
- **Scalar constant 2:** Jin (July 2026); Lorist–Schwenninger (`arXiv:2608.03841`, August 2026).
- **Complete (cb) constant 2:** OpenAI (`openai/math`, *"A direct proof of the complete Crouzeix inequality"*, September 26, 2026, with Lean 4 formalization); Åhag–Czyż–Virtanen (`arXiv:2608.27346`, August 2026, settling dimension `≤ 3`).
- **COR route:** Scalar COR is proved by Badea–O’Loughlin–Virtanen (`arXiv:2609.03637`, September 2026), whereas abstract complete COR for general operator algebras is disproved by Åhag–Czyż–Virtanen (`arXiv:2608.27346`).
- **Remaining open problems:** Multi-operator / joint spectral-set bounds and non-normality-dependent constants `< 2` remain open in the literature, but are not pursued here.

Historical August 2026 logs: Johnson numerical scout in
`experiments/2026-08-16-baseline/` (max observed scalar and cb-probe
ratios = 2.0000) and the first Lean lemmas in `lean/NilpotentShift.lean`.
See `docs/notes/2026-08-16-first-session.md` and `docs/notes/2026-12-06-archive-closeout.md`.

Stage gates and historical ladder are in [`docs/ATTACK_LADDER.md`](docs/ATTACK_LADDER.md) (closed out 2026-12-06).

## Isolation rules
- This repository is independent of the AppSprout CEM repositories (Torquon-GB, Phenara, Unsga3, CannaSage, etc.).
- Agents here may **read** public or explicitly shared operator logs, numerical-range samples, and matrix ensembles from the CEM repositories.
- Agents here must **not** open pull requests, modify files, or create issues in any CEM repository.
- Agents in the CEM repositories may **read** settled theorems, Lean lemmas, and documented constants from this repository.
- No Git submodules, package dependencies, or shared build steps that create tight coupling.
- Any imported CEM data lives under `data/imported/` as static snapshots.

## Sibling CEM context (read-only awareness)
- **Torquon-GB**: gearbox stage stiffness / transfer / damping matrices under tolerances.
- **Phenara**: structural operators, multi-body transfer maps, manufacturing-process operators for space-economy systems.
- **Cultivation / CannaSage**: environmental-control and multi-zone Jacobians.
- **Unsga3**: multi-objective evolutionary framework used in hybrid loops with the above.

## Immediate engineering value
Both **scalar and matrix-valued (complete) Crouzeix bounds with sharp constant 2** are now settled and may be cited read-only by CEM evaluation pipelines via [`docs/cem-relevance.md`](docs/cem-relevance.md) for residual control, matrix-function / MIMO transfer error estimates, and outer-enclosure tolerance envelopes on non-normal operators.

## Repository layout
- `docs/` — attack ladder, attack plan, open problems, CEM relevance notes
- `lean/` — Lean 4 formalization (mathlib)
- `numerical/` — Python / Julia scouting scripts
- `data/` — imported CEM snapshots + synthetic test matrices
- `experiments/` — notebooks and ratio computations

## How to contribute
See `CONTRIBUTING.md`. All work stays inside this repository until a result is settled and documented for optional use by the CEMs.
