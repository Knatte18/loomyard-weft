---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`5219f9e6e`): `tools/retro/retro.sh` reads usage, shed and review records under the shallowest `_lym` directory of the tag's tree, and its header says so.
  `buildRecords` in `tools/retro/retro_integration_test.go` takes an anchor,
  and `TestRetroScript_WritesTheFiguresOfEachRun` also runs the script over an anchored repository and compares its usage, rows, facts and keys files.
  Red check: with the awk `END` block printing `_lym` alone, the test failed with all four anchored files empty.
- F1, from the self-check (`850770610`): the script lists the tree with `core.quotePath=false` and passes the usage paths to `xargs` NUL-separated.
  The anchored fixture's directory is now `back ände`.
  Red check: with that fixture and the script of `5219f9e6e`, the same test failed with all four anchored files empty.
  The run did not isolate the space from the non-ASCII letter.
- F2 (`92f270205`): `repoPath` in `internal/fabricengine/anchoredrecords.go` reads an unmarked revision at its root when only the root holds `_lym`.
  The `AnchoredRecords` comment, `internal/reportengine/doc.go` and the header of `tools/tokencount/main.go` state the new fallback.
  As the review proposed, no test was added, so no test covers the new branch.
- F3 (`98aa38223`): the comments the finding names say "anchor-relative".
- Change description: `_lym/landing/summary.md` now covers the retro script, the new fallback and the retro test; `lym loom validate-description` passes.
- Test cost: the second script run put `tools/retro` past its cost baseline (processes 27 against 14, git calls 24 against 12),
  so the rise is stated with `lym gate baseline raise`.

## Self-check

- fix-code-correctness: LOW, the retro script reads nothing under an anchor with a non-ASCII name: fixed.
- fix-proposal: LOW, the same defect: fixed, merged with the line above.
- fix-code-consistency: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
