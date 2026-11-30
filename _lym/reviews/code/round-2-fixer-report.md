---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `7660cd71d`):
  - `docs/research/bolt-readme-settings-study.md`: the level list names `full`.
  - `docs/research/orch-unattended-rules.md`: the title and the lines naming the level say `full`; the file keeps its name.
  - `docs/research/README.md`: the index line for that report says "full-autonomy rules", a use of the level's name the finding did not list.
  - `_lym/landing/summary.md`: dropped the design-decision bullet saying the research documents keep the old name. `lym loom validate-description` passes.
- Self-check follow-up (commit `f560a96c2`):
  - Both dated reports say the level was later renamed from `unattended` to `full`.
  - `_lym/landing/summary.md` names the research documents in its "Texts" bullet. `lym loom validate-description` passes.

The change is markdown only, and no test gate was run.

`docs/research/README.md` says a report is not rewritten when the code changes.
The finding's ruled scope renames the level in two dated reports anyway, and the note in each one records that.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `orch-unattended-rules.md` reports the new name as read at a commit that predates it: fixed (note added under the date line).
- fix-proposal, LOW, dated reports rewritten against the folder's convention: fixed differently — the rename stays, since it was ruled in scope, and each report now notes it.
- fix-proposal, LOW, the change description no longer mentions `docs/research/`: fixed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
