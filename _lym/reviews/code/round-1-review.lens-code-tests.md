```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Critical behaviours and the tests that pin them**

1. **A report that needs landing kinds reads the same board commits and gets the same labels as before** (`readRest` runs before `readOlderLabels` and `assemble`, `landings.go:178-185`). Pinned by the landing test's board-read rows. They assert the exact `w.board.fileReads` map and each landing's kind (`landings_test.go:480-541`, assertion at `:561`). Each row's board commits after the window's close are expected read once, so a skipped `readRest` fails them.
2. **`doneAfter`'s incremental read finds the same close as the old whole-history lookup.** Pinned by `landings_test.go:494-506` and `:509-519`. In the first, a done mark at 170 closes the window before the landing at 210, so the landing stays unmapped. In the second, a done mark at 215 maps it. Both run `joinTime` before `readRest`, so they reach the lazy path.
3. **A one-slug listing does not read the board past the listed slug's close when another slug's window cannot claim its landing** (`mayClaim` returns false). Pinned by the new `TestListLanded` row at `landed_test.go:130-149`. If `mayClaim` always returned true, the other slug's window would claim `O1` and its `doneAfter` would read `late`, so the row would fail. The expected values are literals (`L1`, `late`), not derived from the code.
4. **A one-slug listing still finds a time-join clash between the listed slug's window and another slug's window, so the listed run stays unmapped as in the full listing** (`mayClaim` returns true and the second `claim` loop runs, `landings.go:467-480`). None. No row sets up another slug's window that claims the listed slug's commit. If `mayClaim` always returned false, or the second loop were dropped, every test would still pass, but a one-slug listing would give the run a landing that the full listing leaves unmapped. The Goal asks for exactly this agreement, and `c5686f971` records it breaking before.
5. **`joinOnly` keeps the kind of no labels and drops the "no board commit holds an entry" finding** (`landings.go:571-578`). None. This is not critical: `ListLanded` reads only `Commit`, `Committed` and `Tag` (`landed.go:130-143`), and no record or run state depends on it. No finding.
6. **A board read error in `readNext` mid-way through `doneAfter` or `readRest` propagates.** None. This is a single error path, not critical. No finding.

**Test economy:** the diff adds one row to the existing table test `TestListLanded`, plus an `unreadBoard` field beside the existing `unread`. No new top-level test, no duplicate of an existing row, and no assertion on static prose.

**Findings**

- **MEDIUM, design.** Location: `internal/reportengine/landed_test.go:130-149`. No test pins that a one-slug listing still detects a time-join clash from another slug's window. That path is `mayClaim` returning true and the second claim loop in `joinTime` at `internal/reportengine/landings.go:467-480`. Evidence: the only `joinSlug` row (`landed_test.go:130-149`) places the other slug's unclaimed `O1` before `L1`, so it covers only the `mayClaim == false` branch. Breaking the true branch makes the one-slug listing map a landing the full listing leaves unmapped, which is the mis-join divergence `c5686f971` names and the Goal asks to avoid.
  - Fix: add one row to `TestListLanded` with `slug: "derived"`. In it, another slug's window opens before the listed slug's landing, holds no earlier unclaimed commit, and closes after that landing. Expect the derived run's reason `no landing commit joins the tag` and an empty commit, matching what a full listing gives.

Tool calls: none. Throwaway repositories created: none.
