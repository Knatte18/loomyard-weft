```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what else reads, asserts or describes it, and flag any of those the diff leaves wrong.

**Affected set, per change:**

1. **New `dobbyengine.LeftoverHaltedReview` kind.**
   - Code that reads `LeftoverKind`: `tearDownLeftovers` (`dobbydeps.go:752`), `tearDownLeftover` (`dobbydeps.go:800-801`) and `leftoverPairStays` (`landedpair.go:31-33`). All covered.
   - Docs: `dobbyengine/doc.go:202-209` is covered. `pattern/PATTERN-pair-remote.md:122-127` lists every kind of leftover pair the dobby tears down and is not updated (F1).
   - Research reports under `docs/research/` that mention leftover pairs record past runs and need no change.
2. **New `RunView.Review` field, set in `dobbyRunViews`.**
   - Other places that build a `RunView`: `dobbyreads.go:193` (`parkedHoldsNoSlot`), `runviewstatus.go:19` and `dobbydeps.go:697` (catch-up waits). None of them decides a leftover, so none needs `Review`. Covered.
   - Tests: `TestLeftoverKind` covers the field. No test pins `dobbyRunViews` setting it from `origin_branch`; I raise no finding for that.
3. **`tearDownLeftover` now passes `Landed: true` for a halted review.**
   - The contract it relies on is the doc of `pairteardown.Request.Landed` (`teardown.go:58`): "Landed says the caller knows the pair's work landed, so its board entry is marked done after the removal."
   - Also affected: `removalOf`'s doc (`removal.go:54-57`, "A landed review pair…") and the Board-claim section of `pairteardown/doc.go:100`.
   - All three now meet a caller that sets `Landed` on a run that did not land, and none was updated (F2).
4. **New `leftoverPairStays` and `haltedReviewPairStays`, and the new reason `haltedReviewPairStands`.**
   - Read by `tearDownLeftover` only. The integration test asserts the reason string. Covered.
5. **The `fileLengthRatchet` entry for `dobbydeps.go`.**
   - Lowered from 1267 to 1266, which matches the file's current 1266 lines. It shrinks, so nothing is loosened. Covered.
6. **Compressed lines in `dobbyengine/doc.go`.**
   - The file is now at exactly 1000 lines, so it is within the cap. The Told-geometry line still names `PATTERN-cwd-resolution`. Covered.
7. **Commit messages and departures.**
   - No range commit carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none needs one.
   - The directive declares no PATTERN changes, so there is nothing to check landed.

**Findings:**

- **F1 — MEDIUM, consistency.** `pattern/PATTERN-pair-remote.md:122-127`. The background lists the leftover pairs the dobby tears down: "a landed run's pair, a cancelled run's pair its cancel did not keep, an ended run's pair through the origin reconcile, and a handed-over run's local pair in local mode". The diff adds a fifth kind, the halted review's pair, and leaves this repository rule document out of date.
  - Evidence: `pattern/PATTERN-pair-remote.md:122-127` and `internal/dobbyengine/leftover.go:38-41`.
  - Fix: add the halted review run's pair, removed locally once neither its reviewed branch nor its pull request stands, to that list.

- **F2 — LOW, consistency.** `internal/beamcli/dobbydeps.go:801`. `tearDownLeftover` sets `pairteardown.Request.Landed` for a halted review whose work never landed. The field's documented contract is "Landed says the caller knows the pair's work landed", and `removalOf`'s doc says the same about "a landed review pair". Those contracts now describe the halted review wrongly, and the diff updates neither.
  - Evidence: `internal/pairteardown/teardown.go:58`, `internal/pairteardown/removal.go:54-57` and `internal/pairteardown/doc.go:100`.
  - Fix: reword the `Request.Landed` doc, and the `removalOf` and Board-claim docs, so they cover a caller that has the board entry marked done for a review whose subject is gone. Alternatively, give that case a flag that states its own meaning.

I created no throwaway repositories.

Tool calls:
1. Grep for code that reads `LeftoverKind`, for places that build a `RunView`, and for docs that mention the leftover teardown. The manifest did not list them.
2. `dobbyengine/doc.go` lines that mention kept pairs and the teardown, plus `dobbyreads.go:180-200`. The manifest did not cover the other `RunView` builder.
3. Grep for "kept" and "teardown" in `dobbyengine/doc.go`, and for review pairs in the `pattern/` background files. The manifest read no `pattern/` file.
4. `pattern/PATTERN-pair-remote.md` lines 84-95 and 120-145, plus `dobbyengine/doc.go:208-220`. I needed the background's exact text on leftover pairs.
