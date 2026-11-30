```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with a concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- **`Config.BatchWait`** (`config.go:56`):
  - 10 gives 10m; 0 gives 0; -2 gives 0 with one Warn. Correct.
- **`Finalize.Call` gather hook** (`finalize.go:361`):
  - A first pass has `front=false` and calls `gatherBatch`.
  - After `landUnderLock` frees the lock, the loop sets `front=true` and the wait is skipped.
  - A run resumed after a crash mid-wait has `returningFromFixer` false, so it waits again.
  - Correct.
- **`gatherBatch` early exits** (`finalize_gather.go:250-265`):
  - Window 0, nil `Runs`, nil `Queue`, nil `MemberDeps` and batch size 1 each return nil.
  - A failed `Queue.Read` gives a Warn and nil.
  - A run that needs GitHub has no entry, so `found=false` and nil.
  - An entry with a failed, conflict or landed outcome returns nil.
  - Correct.
- **`gatherBatch` loop, deadline:** `now == deadline` returns nil and logs. Correct.
- **`gatherBatch` loop, poll spacing:**
  - The first poll has `waitedFor=nil` and a non-empty due list, so it logs and uses the 5s base.
  - An unchanged due list doubles the spacing 10s, 20s, 30s, then stays at 30s.
  - The sleep is `min(pause, deadline-now)`, which is always positive.
  - Correct.
- **`gatherBatch` loop, own entry gets an outcome mid-wait:** **wrong** (F1).
  - Case: runs A and B are on parent `main`. B is in `gatherBatch`, waiting for a third run C that is due within the window.
  - A joins, finds nobody due, takes the lock and leads a batch that takes B, which is live with no outcome. A lands B with `SetLanded`.
  - B's loop read its own entry once, before the loop, so it never sees the landed outcome. It sleeps on until C joins or the deadline passes, up to the full window.
  - Only then does it reach `landUnderLock` and `actOnOutcome`, which gives `queueHeld`, then `landHeld`.
  - The same happens when the leader's bisection gives B `failed` or `conflict`: B idles for the window before its fixer or conflict session starts.
- **`gatherBatch` loop, `PauseCovered` returns an error:** **wrong** (F3). It returns nil with no Warn, so the read failure is swallowed. The doc comment says a failed read ends the wait with a Warn.
- **`gatherBatch` loop, `Sleep` failures:**
  - A cancelled context gives an ending that carries `cancelErr`. Correct.
  - A non-context `Sleep` error fails the call. The production `sleepContext` only returns `ctx.Err()`, so this path is unreachable in production. Correct.
- **`queueHoldsFullBatch`:**
  - Batch max 2 with one other live entry with no outcome gives 2 ≥ 2, true. Correct.
  - When the caller's own entry already has an outcome, it still counts as 1. That case is F1's.
- **`runsDue`:**
  - A failed `Runs` read or a failed `Entries` read returns the error, which becomes a Warn and the run goes to the lock. Correct.
  - A run with any queue entry is skipped. That includes a stale entry a dead earlier process of the sibling left, which no one has pruned yet. Minor; not filed.
- **`runsDue` and `timeToFinalize`, a sibling past its row's median:** **wrong** (F2).
  - Case: a sibling sits at PR-Review on `main` under `beam.pull_request: review`, waiting hours for the operator.
  - PR-Review's median, pooled from runs that pass the row at once, is about 0s.
  - The estimate is `left - min(spent, median[current])`, which is at least the sum of the medians of the later rows, here 0. So the sibling counts as due at every poll.
  - It never joins the queue, because a GitHub landing writes no entry.
  - Every landing on `main` therefore waits out the full window.
  - The same holds for any run long past its median in a late row: Drift-Await, a gate-slot wait, an operator wait. It also holds for a run whose status still reads `running` after its process died.
  - Once overdue, the estimate stops moving and always lands inside the window.
- **`timeToFinalize` normal cases:**
  - Current row not among the rows, or at or past Finalize: returns false. Correct.
  - Part way through the current row: the medians from that row on, less the time spent. Correct.
- **`currentRow`:** an empty current with rows gives `Rows[0]`; empty with no rows gives `""`. Correct.
- **`rowEnteredAt`:** last visit of the current row gives its start; last visit of another row gives that visit's end; an empty history gives zero, so spent is 0. Correct.
- **`rowVisits`, consecutive entries of one row:** **wrong** (F4).
  - Case: Code-Burler-Review is called at 10:00 and halts at 10:05. The operator resumes at 13:00, and the second call ends at 13:10.
  - The two consecutive entries merge into one visit from 10:00 to 13:10, 3h10m long.
  - `HistoryEntry` says the time between one entry's end and the next entry's start is time no step ran, but the visit counts it.
  - That inflates the medians and so the estimates. A sibling that is in fact due can be judged past the window and not waited for.
- **`rowVisits`, folded entries:** `LastAt` set gives end = `LastAt`. Correct.
- **`rowMedians`:**
  - An odd count gives the middle value; an even count gives the mean of the two middle values; a row with no timed visit is absent and reads as 0. Correct.
  - A running run's last visit at its current row is excluded. Correct by its own definition.
- **`parseStamp`:** `""` gives zero. RFC 3339 text with fractional seconds is accepted by Go's parser. Correct.
- **`gatherRuns`:**
  - A failed `OpenHub` or `ListTasksFull` returns the error, which `gatherBatch` turns into a Warn. Correct.
  - A failed read of one run gives a Warn and skips that run. Correct.
- **`readGatherRun`:**
  - No worktree, origin record or status file gives `found=false`. Correct.
  - A failed `RowNames` read gives nil rows, so the run is never waited for, as its comment says. Correct.
  - `Slug` is `seedSlug(WorktreeName)`, the same form as `Deps.Slug`.
  - `ParentBranch` comes from the origin record. `landingBranches` reads that same record through `resolveLandingParent`, so the two forms match. Correct.

**Findings**

- **F1 — MEDIUM, design**, `internal/landingshed/finalize_gather.go:259-306`
  - Summary: `gatherBatch` reads its own queue entry once, before the loop. When a leader lands the caller, or gives it `failed` or `conflict`, during the wait, the caller sleeps on for up to `landing.batch_wait_min`. That delays its Done, or its fixer, and the tasks that depend on it.
  - This is the usual case for a non-leading member of a gathered batch that still has a run due.
  - Evidence: `finalize_gather.go:259-265` (the single read) and `:271-312` (the loop never re-reads it); `finalize_batch.go:84-96` (a leader takes any live entry with no outcome).
  - Fix: re-read the caller's entry on every poll, and return nil once it has an outcome.
- **F2 — MEDIUM, design**, `internal/landingshed/finalize_gather.go:365-380` and `:351-353`
  - Summary: the estimate subtracts at most the current row's median. A run past its median, in a row whose later medians sum inside the window, is due forever.
  - Such runs include one at PR-Review waiting for the operator, which never joins because a GitHub landing writes no entry. They also include a blocked or dead run whose status still reads `running`.
  - Each makes every landing on the parent wait out the full window. The board entry asks to wait only for a sibling whose estimate falls within the window.
  - Evidence: `finalize_gather.go:379` (`left - min(spent, medians[current])`); `contracts/recipes/darn-recipe.yaml:301` (PR-Review comes just before Finalize); `finalize_queue.go:39-41` (a GitHub landing joins no queue).
  - Fix: stop waiting for a run whose time in its current row has passed its median by more than a bound, or whose landing needs GitHub.
- **F3 — LOW, design**, `internal/landingshed/finalize_gather.go:294-297`
  - Summary: a failed `PauseCovered` read ends the wait silently. The function's doc comment says a failed read ends the wait with a Warn.
  - Evidence: `finalize_gather.go:295` (`err != nil || paused` returns nil, with no log).
  - Fix: route the error through `stop("the pause record", err)`.
- **F4 — LOW, design**, `internal/landingshed/finalize_gather.go:444-458`
  - Summary: `rowVisits` merges consecutive entries of one row into a single visit from the first call's start to the last call's end. The visit then includes halt, pause and operator time between the calls, which inflates the medians and makes the wait miss siblings that are in fact due.
  - Evidence: `finalize_gather.go:451-453`; `internal/shedengine/status.go:87-88` (the gap between entries is time no step ran).
  - Fix: sum each entry's own `StartedAt` to `At` or `LastAt` span within a visit.

**Tool calls**

1. grep for `landingDeps(` callers and for history `Producer` writers in `reroute.go`: to confirm that history producers are row names, and to find where `ParentBranch` is built. My context lacked the caller.
2. grep of `sharedbootstrap.go` for `parentBranch`: to find the source of Finalize's `Deps.ParentBranch`, which my context lacked.
3. Read `landingBranches` lines 17-37: to see how the parent branch is resolved, which my context lacked.
4. Read `landingbranches.go` lines 38-60: the rest of that function, which shows the origin record as the source. My context lacked it.
