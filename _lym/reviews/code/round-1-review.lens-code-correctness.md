```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each changed function and branch of `internal/shedarbiter/call.go` and `call_test.go` step by step, using a concrete case for each.

**Cases run:**

- **`settleFresh`, the pre-start marker write succeeds and Start succeeds:** correct.
  - The marker is `{Attempt: N, Deadline}` from before Start.
  - `recordStartedArbiter` adds the strand once Start returns.
  - `finish` removes the marker.
  - `settlerRefusal` (`circling.go:261`) reads `found && now < Deadline` and ignores `StrandGUID`, so the arbiter is admitted during Start and others are refused.
- **`settleFresh`, the pre-start marker write fails:** correct, but a spawn is spent.
  - It returns the raw `loom: write arbiter record` error with no way forward.
  - The attempt record and prompt are already on disk with no strand.
  - A later call goes through `settleExisting`, attaches by output files and finds nothing, so it hands on as `missing`.
  - The spawn spent with no agent ever started comes from the attempt being written before the start, which is not new. The missing way forward on this new error site is new (finding 3).
- **`settleFresh`, Start fails and the marker removal succeeds:** correct.
  - `errors.Join(err, nil)` keeps `err`, and `%w` keeps it reachable for `errors.Is`.
  - The message reads "start the arbiter agent: <err>; <way forward>".
- **`settleFresh`, Start fails and the marker removal also fails:** reported, and the state is consistent.
  - The joined message names both failures, with a newline from `errors.Join` inside the sentence (cosmetic).
  - A strandless marker stays until the deadline. Other callers are refused for up to `Settings.Timeout`, though no agent runs.
  - That is the only way out, since the marker cannot be removed.
- **`settleFresh`, `recordStartedArbiter` fails and Stop succeeds:** correct. The marker is removed, and the error is the record error, joined with any removal error.
- **`settleFresh`, `recordStartedArbiter` fails and Stop fails:** the hold is kept as the comment says.
  - The marker stays strandless, or keeps whatever the failed write left.
  - The returned error names the stop failure.
  - The later call is traced under the `settleExisting` cases below.
- **`settleExisting`, strandless marker of the same attempt with `attempt.StrandGUID == ""`** (driver killed during Start):
  - `markerOwned` is false and `guid` is empty, so `extendDeadline` returns false.
  - A future deadline leads to `attachAndConclude("")`, which attaches by output files: correct.
  - A past deadline leads to a `missing` hand-on, and `finish` removes the marker. A live arbiter, if any, is not stopped because no strand is known. This matches the pre-diff behaviour without a marker.
- **`settleExisting`, strandless marker with `attempt.StrandGUID` set** (killed between the two writes of `recordStartedArbiter`, or the marker write failed and Stop failed):
  - The guid is taken from the attempt.
  - `extendDeadline(..., writeMarker=false)` extends the attempt deadline but leaves the marker's.
  - The call then attaches for the extended remainder, while `settlerRefusal` reads the old marker deadline and refuses the arbiter's verb after it. This is finding 1.
- **`settleExisting`, strandless marker with the attempt past its deadline and `attempt.StrandGUID` set:**
  - It hands on as `missing` without stopping the strand.
  - This matches the pre-diff behaviour, since an unowned marker and no marker take the same branch. It is not new.
- **`settleExisting`, an owned marker with a strand:** behaviour unchanged.
- **Second concurrent call during the first call's Start** (for example a manual `lym loom arbiter`):
  - The attempt record exists, so it goes through `settleExisting`.
  - The strandless marker is not owned, so it attaches by output files. If no run is live yet, it hands on as `missing`, and `finish` removes the first call's marker while that arbiter may run.
  - The same race existed before, when the first call would write the marker later. It is narrow and not new.
- **The `arbiterInFlightFrom` / `arbiterHolds` readers of a strandless marker:**
  - The marker is found, but no live row carries `GUID ""`, so the arbiter reads not alive and `arbiterHolds` is false for the whole Start.
  - Before the diff the marker was absent during Start, so the reading also stood "not held". No regression, but the hold is still missed there (finding 2).
- **The test `a marker that cannot be written…`:**
  - `onStart` removes the marker file and makes a directory at its path, so the `os.WriteFile` inside `recordStartedArbiter` fails with EISDIR.
  - Stop succeeds, `os.Remove` removes the empty directory, and the error is returned.
  - The test still fails on the write made after the start, as its name says: correct.
- **The test `TestCall_StartFailureReleasesTheHold`:** correct. Start fails after `onStart` with nil, the marker is removed, and the read finds nothing.

**Findings:**

1. **LOW**, `design`, `internal/shedarbiter/call.go:166-179` (`settleExisting`) together with `extendDeadline` at `call.go:237`.
   - **Summary:** a strandless marker over an attempt record that has a strand is treated as not owned. `extendDeadline` then moves the attempt's deadline out for usage-limit waits but not the marker's, and the call attaches for the extended remainder.
   - **Effect:** `settlerRefusal` (`internal/loomcli/circling.go:261`) judges the old marker deadline, so the arbiter's own `circling accept` or `continue` is refused while the call still waits on it.
   - **When it happens:** only after a crash between the attempt write and the marker write of `recordStartedArbiter` (`call.go:350-355`), or after a failed marker write followed by a failed Stop.
   - **Evidence:** `call.go:168`, `call.go:173-179`, `call.go:237-239`, `circling.go:261`.
2. **LOW**, `design`, `internal/shedarbiter/call.go:327` (the strandless marker during Start), read by `internal/battencli/wire.go:171-176` and `internal/battenshed/notice.go:387`.
   - **Summary:** while Start blocks, which the commit says can last until the session ends, `arbiterInFlightFrom` finds the marker but matches no live row to `StrandGUID ""`. It reports `Alive: false`, so `arbiterHolds` does not hold the parent notice while the arbiter runs.
   - **Not a regression:** before the diff the marker was absent, so the result is the same. The cause the commit identifies still defeats this second reader of the hold.
   - **Evidence:** `wire.go:171-176`, `notice.go:387`, `call.go:325-331`.
3. **NIT**, `design`, `internal/shedarbiter/call.go:327-329`.
   - **Summary:** the new pre-start `WriteArbiterMarker` failure is returned raw (`loom: write arbiter record …`), with no `wayForward(c.deps)` clause. The Start-failure branch two lines below carries one.
   - **Evidence:** `call.go:327-329`, `call.go:333`, `internal/loomengine/arbiter.go:303-305`.

No throwaway repositories were created.

Tool calls:
1. `sed`/`grep` over `internal/shedrun/paths.go`, `internal/loomcli/arbiter.go:160-180`, `internal/battencli/drive.go:600-616` and `writeArbiterJSON` in `internal/loomengine/arbiter.go`. My context lacked the marker path wiring of each caller and whether the marker write is atomic, which decides what a concurrent reader and the unwritable-marker test see.
