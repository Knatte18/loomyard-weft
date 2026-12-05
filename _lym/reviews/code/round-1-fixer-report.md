---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

Each fix except F4 is its own commit, `<target>: fix <id> — ...`; the change description is not committed.

- **F1** (`boardengine`): deleted `Board.ClearProjectRunStatus`, its line in `doc.go` and `TestClearProjectRunStatus`. The helpers `backdateBoardFile` and `boardFileWritten` stay, since other subtests use them.
- **F2** (`loomengine`): added the eight `split.*` keys to `ConfigSpec`'s `RetiredKeys` with their former categories: `none` for `reviewer_model`, `fixer_model`, `judge`, `max_bounces` and `hard_max_bounces`, `guard` for `reviewer_fan`, `fixer_fan` and `auto_accept`.
  Added a `hub stack` row in `TestLoadConfig_Loads` (a local `split: {reviewer_model: x}` loads) and a row in the local guarded-key refusal test (a local `split.reviewer_fan` is refused).
  The summary's Design-decisions bullet now separates the default and worktree layers, which warn, from the local layer, which admits or refuses by former category, and says a flat `split_*` key stays refused there.
  Red-checked: with the `split.reviewer_model` and `split.reviewer_fan` entries removed, `TestLoadConfig` failed on both new rows (3 failures); restored, it passes.
- **F3** (`configsync`): added an arras row to `TestReconcileHubWideAt_ProfilesStillLoadAfterARecipesBlocksDrop`: a profiles file with `arras` blocks holding `loom.split` keys, one tuned, and `defaults.arras: light`.
  It runs the reconcile and the registered reinterpretations, asserts the two flagged drops, and asserts the file loads with no arras default.
  Restored the arras blocks and `defaults.arras: solid` in `testdata/profiles-flat.yaml`; the flat-file subtests pass with it.
  Red-checked: with `ReinterpretArrasDropped` made to skip every entry, the new row failed (no lines, `defaults.arras = "light"`); restored, it passes.
- **F4**: `**Blast radius:** hub` in `_lym/landing/summary.md`; `lym loom validate-description` accepts it.
- **F5** (`loomcli`): removed the `raddleEntryTask` field, its closure and its call; the condition is now `if !held`; trimmed the doc comment.
  Removed `entryNotTask`, the `raddleEntryTask` line in `decisionFake.deps` and the `EntryNoLongerATask` row.
- **F6** (`battencli`): `ClearDoneRun`'s doc now lists the status and child-recipe records.
- **F7** (`loomshed`): dropped the `UnderTheRowsOwnStatus` row; the subtest is now the single other-producer case. The shapes test runs under the fixture's default producer `Raddle-File` (`raddlefile_test.go:91`), so no coverage is lost.
- **F8** (`battencli`): dropped the `{"arras", false}` row.

The gate (`lym gate test`, tier0) passed for the six touched packages before the commits, and again for `loomcli` and `loomengine` after the comment fixes.
`lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, the flat `split_*` names are not retired in `RetiredKeys` — fixed differently: the flat names were refused in the local layer as moved names before and are refused as not in the template now, so no key is added; the summary bullet now says so.
  Flat names stay refused, so the behaviour is unchanged; only the refusal text differs.

## Disputed

None.

## Deferred

None.

## Rulings

None.
