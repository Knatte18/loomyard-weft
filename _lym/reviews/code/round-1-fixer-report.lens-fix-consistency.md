Scope: fix-consistency check of the change set — whether any twin of a changed text was left as it was.

**Findings**

1. **LOW**: `internal/dobbyengine/piecer.go:44` and `:125`.
   - **Changed text:** the `sendOwedLine` / `settlePiecer` behaviour. A failed send now counts an attempt only on a probe tick.
   - **Stale twins:** the `piecerPostAttempts` comment still reads "how many ticks try a line … before it is dropped". The `PiecerState.Attempts` comment still reads "Attempts counts the ticks that tried to post OwedLine".
   - **Evidence:** `sendOwedLine` (`piecer.go:541`) now says "the piecerPostAttempts bound spans probe ticks rather than the fast scheduling ticks". A non-probe tick no longer counts, so both comments overstate what is counted. F1's fix asked only for `sendOwedLine`'s doc comment, but these two describe the same bound.

2. **LOW**: `docs/overview.md:2228` and `internal/beamsetting/beamsetting.go:6-7`.
   - **Changed text:** F4 added `beam.piecer` and `beam.piecer_timeout_min` to `unnamedBeamKeys` as worktree-wide keys.
   - **Stale twins:**
     - `beamsetting.go:6-7` says "the two worktree-wide keys of the dobby's batched report … are beam.orch_wake_batched and beam.report_batch_min". It does not mention the two piecer keys, which are also declared in that package.
     - `docs/overview.md:2228` lists "beam.orch_wake_batched or beam.report_batch_min in a worktree's beam.yaml" as an operator-only change. It omits the piecer keys.
   - **Caveat:** both texts predate the fix and no review finding named them. I found them only through the F4 key search. They are a mismatch with F4's premise, not something the fix made wrong.

I found no mismatch on F3, F9 or F5/F6/F7:
- The F3 wording matches `piecerTakesStall` (`piecer.go:271`).
- The F9 line no longer contradicts its own first bullet.
- The `recordPiecerSettle` and `settlePiecer` doc comments agree with the code.

**Calls**
1. `grep` for `ReportBatchMinKey`/`report_batch_min` across `.go` and `.md`, plus `piecerPostAttempts`/"Attempts counts" — to find twins of the F4 key list and the F1 attempt bound that my context lacked.
2. `Read` of `internal/beamsetting/beamsetting.go` lines 1–12 — to see the package comment that groups the worktree-wide keys.

No throwaway repositories created.
