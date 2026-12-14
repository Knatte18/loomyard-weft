```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes, each with a concrete input.

**List: function or branch, the case I ran, and the result**
- `pauseArgs`: `when=during` is refused, which is correct. `row` not in `item.Rows` is refused, which is correct. On a run with no task worktree, `item.Rows` is empty, so any row is refused with "has no row X; pick a row from the list" rather than the worktree refusal. The error is misreported (F4).
- `checkRunAction`: `slug=""` is refused as "no run  of this hub is in flight", which is correct. A run owned elsewhere gets `ownerRefusal`, which is correct. A parked run is let through, matching what the panel offers, which is correct. `args` runs before `actionDir`, which causes F4.
- `actionDir`: `inPrime` returns the prime; nil `WorktreeOf` or not found returns `worktreeAbsentRefusal`. Correct.
- `runHalts`: an empty history gives nil, which is correct. A halt with no entry after it is shown as open. During a resumed call no entry has been written yet, so the halt shows "open" while the run is running (F1). A halt followed by the resumed call's entry shows the end of that call as the resume time, so the time is wrong (F2). A halt whose next entry is a skipped entry shows "went on" because the label stays pending (part of F1). A halt followed by a goto shows "goto &lt;target&gt;", which is correct.
- `reachedRows`: a goto entry is skipped, which is correct. A current row that is not yet in the history starts at `RowSince`, which is correct. A current row reached earlier spans from its first start to now, as the docs say. An empty history on a running run gives one current fact, which is correct.
- `rowLines`: with no known start, `axisStart` is zero, every bar is placed at 0 and is 2 wide, and nothing panics. Gate spans with a missing end are skipped, and halt ticks are placed. Correct.
- `rowRounds`: a run owned elsewhere or a read error gives empty rounds. A review directory with no Bouncer row is keyed under `""` and has no effect. Correct.
- `runActions`: a run owned elsewhere gets `Refusal`. Empty `Rows` produces `worktreeAbsentRefusal`, but `Rows` is also empty when the worktree is present and its seed or recipe does not read. The tooltip then says the worktree is not on this machine (F3). The status condition shows a running flight or a refusal since `RowSince`, which is correct.
- `runStrip`: no rows and no facts give width 0 and no boxes. Rows not read fall back to the reached rows, and the current box gets `at-&lt;state&gt;`. Correct.
- `runsPanel.Render`: a read error shows its cause and "No run to show". The prime entry with no slug is dropped. The chip counts are correct. The default sort is ascending `RowSince`, so the longest at row comes first and an unknown time sorts last. Correct.
- `runStateMatches` and `pickerLinks`: correct.
- `sortRuns`: a key no column has falls back to the time sort. Correct.
- `selectedRun`: an empty or unknown slug, or a runs read error, each returns its notice. Correct.
- `recordGroups`: a run owned elsewhere gets a notice, and an empty list says "no records yet". Mixed written and pending records in one group group correctly, and a pending-only group takes `Records[0].Row`. Correct.
- `recordURL` and `serveRecord`: a segment with `%` or space is escaped, and `PathValue` unescapes it back to `Name`. An unlisted or pending name gets 404, and a run owned elsewhere gets 422. Correct.
- `readRecords`: with no pair it refuses. A seed that does not read gives no rows, so nothing is pending, which is correct. A `stat` error other than not-exist is treated as not written, which is minor and not raised.
- `markdownFiles`, `reviewRecords` and `readDirQuietly`: a missing directory gives none. Three rows share one `run_subdir`, and only the Bouncer row has the Bouncer engine, so the mapping holds. An error from `BouncerRunSubdir` breaks the loop and keeps the earlier rows. Correct.
- `readRuns` resume verdict: `Judge` with `ShedPause` matches `restartAside` without `--resume-parked`, so a parked run is refused as the verb refuses it. The view reads local records where the verb pulls first, which is an accepted approximation. Correct.
- `readRecipe`: if the seed fails to read it returns no recipe and no rows; if only the rows fail it returns the recipe and no rows. Correct.
- `stateCount` URL and inbox `RunURL`: both link to the fixed segment `runs`. A hub whose `view.layouts` has no layout with that segment answers 404 "no such layout" (F5).
- `renderMarkdown`: raw HTML is dropped, `javascript:` links lose their target, and alignment becomes an `align` attribute. Correct.

**Findings**

F1 — MEDIUM, design. `internal/hubview/runhalts.go` `runHalts`: a halt that was resumed shows as "open" for as long as the resumed call runs.
The resume's label is written only onto the next history entry, when the resumed call finishes (`internal/shedengine/persist.go:129-136`). Until then the halt has no following entry, so `Open` stays true while the run's state is running. A resume that first appends a skipped entry also reads as "went on", because the label stays pending past a skipped entry. The fix is to judge "open" from the run's state as well, so that only the last halt of a halted run is open, and to look past skipped entries for the label.

F2 — LOW, design. `internal/hubview/runhalts.go` `runHalts`: "resumed by X, &lt;time&gt;" and "went on, &lt;time&gt;" use `next.At`, which is the end of the following call, not when the run went on.
For a call that halted again, this time is the second halt's time. The fixture shows it: the resumed Weave entry has `StartedAt` −80m and `At` −60m, and the test pins −60m (`runspanel_test.go` `HaltsShowNewestFirstWithHowEachEnded`). The fix is `cmp.Or(next.StartedAt, next.At)`.

F3 — LOW, design. `internal/hubview/runrows.go` `runActions`: `len(run.Rows) == 0` is read as "worktree not here", but `readRecipe` also returns no rows when the worktree is present and its seed or recipe does not read (`internal/viewcli/runs.go` `readRecipe`).
In that case the disabled buttons' tooltip wrongly says the worktree is not on this machine. The fix is to carry whether the worktree stands here separately from the rows.

F4 — LOW, design. `internal/hubview/actions.go` `checkRunAction`: `spec.args` runs before `actionDir`.
For a run whose worktree is absent, a posted `run-pause` or `run-goto` is refused with "the recipe of X has no row Y; pick a row from the list" instead of `worktreeAbsentRefusal`, so the way forward is wrong. The fix is to resolve `actionDir` before `spec.args`.

F5 — MEDIUM, design. `internal/hubview/runspanel.go` `runsPageURL`, used by the `stateCount.URL` built in `hubspanel.go` and by `inboxLine.RunURL` in `inbox.go`: these links always target the layout segment `runs`.
A hub whose own `view.layouts` lacks a layout of that segment answers `refuseLayout` 404 (`internal/hubview/pages.go:231-234,269-272`). The H1, A4 and A6 links are therefore dead there, and `docs/hub-view.md` does not say so.

**Tool calls**
1. Grep of shedengine for resume labels and of the recipe yamls for `run_subdir`: my context did not show how a resume label reaches history, or how review subdirs are shared across rows.
2. Grep for writes of `.By =`, plus `status.go:118-128`: to find the writer of `HistoryEntry.By`.
3. `internal/shedengine/persist.go:115-140`: to confirm the pending label lands on the next non-skipped entry.

I created no throwaway repositories.
