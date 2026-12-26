---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1 (`5f3333113`, `09779745f`), `contracts/stencils/darn/darn-fragment-report.md`:
  a program that runs without a build still goes under `.scratch/`;
  a program that must be built is committed on the task branch for the operator's run and deleted once the output is in.
  The "Commit no raw data" sentence names that exception.
  `09779745f` comes from the self-check: with no parent the writer commits no program,
  and the sentence on a report-only run speaks of the finished branch.
  The `lym-build-places` entry is unchanged.
- F2 (`4e9776040`): the `P1` bench report quotes the seven bullets of block v2;
  the `P2`, `P4`, gap-texts and code-review bench reports link to it.
  The `block-v2.md` of the `P1`, `P2` and `P4` benches is one git blob at `81f3798b9`.
- F3 (`36afc7a79`), `docs/research/glyph/glyph-audit-2026-10-17/report.md`:
  removed the project-directory list, the two per-fork sections and the missed-file list;
  the opening text now says the pooled tables are kept and names commit `81f3798b9` for the whole output.

No test was added or changed.
`lym gate test --guards ./contracts/stencils` passed before the first commits and again before `09779745f`.
Each run noted that explicit targets run no test of the other packages the branch diff reaches.

## Self-check

No fork finding was disputed.

- fix-code-correctness, LOW (with no parent, the named commit is lost in a squash landing): fixed.
- fix-code-correctness, LOW ("commits the report alone" conflicts with the temporary commit): fixed.
- fix-code-consistency, LOW (same conflict on "commits the report alone"): fixed, merged with the above.
- fix-code-consistency, LOW (same squash problem): fixed, merged with the above.
- fix-proposal, MEDIUM (same squash problem): fixed, merged with the above.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
