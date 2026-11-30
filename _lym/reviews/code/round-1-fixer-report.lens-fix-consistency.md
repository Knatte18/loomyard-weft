```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1–F3 changes agree with their surroundings (fix-consistency lens).

**MEDIUM: change description contradicts the added test** (`_lym/landing/summary.md`, `## Tests`; the F1 fix did not update it)

- It still says: "The package's tests and benchmark only gain a `nil` holds argument. The Queue column is read only by people, so no test pins its contents."
- F1 added `TestStartPlaces` in `internal/boardengine/render_test.go` and the `StartPlaces` seam in `export_test.go`, so "only gain a `nil` holds argument" is now false.
- "no test pins its contents" is also stale, because the start numbers the cell shows are now pinned.
- The proposed change is to say that `TestStartPlaces` pins the start places through a test-only seam, while no test pins the cell's layout. After editing, run `lym loom validate-description`.

No other disagreement found:

- The new `docs/overview.md` sentence agrees with the `doc.go` release-queue section, `startOrder` and `queueCell`.
- The tracked-file search outside `_lym` and the changed Go files found no other description of the board files' Queue cell that was left stale. `queueText` in `internal/boardcli/text.go` is the listing's release-queue place, a different column.

Tool calls (1 failed, 1 succeeded):

1. `git grep` for other Queue cell descriptions. It failed on pathspec syntax; my context only had a narrower earlier grep.
2. The corrected `git grep`, plus a read of `_lym/landing/summary.md`. My context had neither the wider phrasings nor the change description.
