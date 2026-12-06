# Attack ladder (internal — archived 2026-12-06)

> **Archived (2026-12-06 — read-only):** Stage 2's concrete target (complete Crouzeix at constant `2`) was settled and Lean-formalized externally (`openai/math`, Sep 26, 2026), while the abstract complete COR route was disproved (`arXiv:2608.27346`). This ladder is closed out as a historical record; CEM consumers should use Stage 4 via `docs/cem-relevance.md`.

Process memo only: stage gates for this isolated operator-theory repo.
Unlock the next floor only when the prior one holds. Do not skip floors.

For the layered campaign (scouting, special classes, dilation, joint ranges),
see `docs/attack-plan.md`. For the open analytic questions, see
`docs/open-problems.md`. This file does not replace either.

## North star (closed out 2026-12-06)

Isolated research on completely-bounded Crouzeix / joint spectral-set
extensions. Scalar Crouzeix (sharp constant 2) is settled elsewhere
(Jin; Lorist–Schwenninger). Complete Crouzeix (sharp constant 2) is now
also settled externally (`openai/math`, Sep 26, 2026; dim `≤ 3` in
Åhag–Czyż–Virtanen `arXiv:2608.27346`). Multi-operator / joint spectral-set
bounds remain open in the literature, but are closed out here.

## Ladder

Unlock the next stage only when the prior floor holds.

| Stage | Floor | What exists | Final archive status (2026-12-06) |
|---|---|---|---|
| **0** | Numerical scout baselines | Johnson scout; ratios ≈2.0000 in `experiments/2026-08-16-baseline/` | Frozen baseline; tests pass |
| **1** | Lean toys / nilpotent-shift lemmas | `lean/NilpotentShift*.lean`, mathlib | Frozen warm-up lemmas |
| **2** | Completely-bounded (cb) constant attacks | `lean/CrouzeixCB.lean`, `lean/CrouzeixCOR.lean` stubs/attacks | **Settled externally** (`openai/math`, Sep 26, 2026, Lean 4 verified); abstract complete COR refuted (`arXiv:2608.27346`) |
| **3** | Multi-operator / joint spectral-set | `docs/open-problems.md` | Closed out (still open in literature; not pursued here) |
| **4** | CEM handoff (read-only) | Documented settled scalar & complete constant-2 citations in `docs/cem-relevance.md` | Active read-only handoff for Phenara / Hygra / Torquon / Unsga3 consumers |

## Isolation rules

- This repository is independent of the AppSprout CEM repositories. Agents
  here must not open PRs, modify files, or create issues in any CEM tree.
- CEM agents may read settled theorems, Lean lemmas, and documented
  constants from here. No automatic dependency is created.
- No Navier–Stokes or Millennium framing belongs in this workstream.

## Non-goals

No 10k-agent theater, no product GTM, no coupling into Unsga3 / Phenara
builds.
