```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked what the diff's changes force outside the lines it touches.

**Per change, the affected set found, and whether it is covered:**

1. **`childImplementer` seam signature `(slug) → (slug, now)` returning `childWeave`.**
   - Its only assignment is `overview.go:438` and its only call is `overview.go:616`. Both are updated.
   - No test outside the diff replaces it (grep found no other `childImplementer =`).
   - Covered.
2. **`poll(slug)` → `poll(slug, now)`.**
   - The single caller is `overview.go:477`, which is updated.
   - Covered.
3. **`overviewRun.ChildBatches` → `ChildWeave`.**
   - Readers are `overview.go` and `overview_test.go`, both updated. No other package reads it.
   - Covered.
4. **Batch-line output shape: count line with a token suffix, a card-count and token column on each batch line, agent lines, a Merriam line.**
   - `overviewdobby.go:90` appends `cells.Batches` verbatim, so the new shape passes through.
   - `overviewdobby_test.go:55,61` uses a hand-built `RunCells` with the old-shaped strings. That is only a fixture of the pass-through, so it is not wrong.
   - `internal/beamcli/status.go:111` builds `NewDobbyRunCells` without `sessions`, and its output changes; see finding 1.
   - The help text in `overview.go` (Long) is updated.
   - The `cli.go` doc is updated.
   - The first description in `docs/overview.md` (around line 874) is updated.
   - The second description in `docs/overview.md:1980-1981`, for the runs strand, is not updated; see finding 2.
   - `contracts/specs/implementer-spec.md:12-13` still states a true subset (cards, state, time, how many left). It is incomplete but not wrong, so it is not a finding.
   - `contracts/specs/webster-spec.md` has no overview text.
   - Partly covered.
5. **New `shuttleengines` import in `battencli`.**
   - `PATTERN-shuttle-provider-seam` allows record readers through `shuttleengines.RecordReaders()`, and `battencli` already imports `shuttleengines` (`wire.go:63`).
   - Covered.
6. **PATTERN rules.**
   - `PATTERN-file-length`: `overview.go` is 900 lines and `overviewweave.go` is 356, both under the cap.
   - `PATTERN-test-only-code`: every new function is reached from the `overviewCmd` wiring.
   - The directive declares no PATTERN changes.
   - Covered.
7. **Commit message 829b50efe.**
   - Its claims match the diff: per-batch card count and tokens, agent lines, Merriam, the total on the count line, the 30-second cache, re-parsing only changed transcripts and the master.
   - It carries no trailers, and none is needed.
   - Covered.

**Findings:**

1. **MEDIUM, class `consistency`, location `_lym/landing/summary.md` ("`lym beam status` is unchanged").**
   - The claim is wrong: `lym beam status` output does change.
   - `overviewBatchLines` (diff 002, lines 123-126) now always adds `overviewCardCount` and `overviewTokenCell` to each batch row.
   - `beamcli/status.go:111` builds `NewDobbyRunCells` with nil `sessions`. Its tokens are therefore unknown, and every batch line gains a `N cards` cell and a `-` token cell.
   - Evidence: `internal/beamcli/status.go:111`, `internal/battencli/overview.go:182-190`, `overviewTokenCell` at diff 002 lines 180-186.
   - Fix: either correct the summary to say beam status gains the card-count and `-` token columns but no agent lines, or leave the token column out when no session reader is wired.
2. **LOW, class `consistency`, location `docs/overview.md:1980-1981`.**
   - The runs-strand description still says the overview "draws how many batches are done and left, then each batch with its state, its time and its cards".
   - It omits the tokens, card count, agent lines and Merriam line that the diff adds. The diff updated only the module description at around line 874.
   - Evidence: `docs/overview.md:1980-1981`.
   - Fix: bring that passage in line with the text at around line 874.

No throwaway repositories created.

Tool calls:
1. Grep for callers and asserters of the changed seams and output, and for docs mentioning the overview batches: the manifest held no repository-wide caller or doc search.
2. Read `docs/overview.md:1975-1990`, `implementer-spec.md:8-22`, the overview mention in webster-spec, and `overviewdobby.go:80-100`: the manifest held only the diff's hunk of `overview.md`, and neither the spec text nor the dobby drawing.
