```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs, including empty, zero and boundary values and failed calls.

**Per function or branch: the case I ran, and whether it holds**

- `Capacity`, 1920x1080 at 500x600 → 1x3; 400x300 → 1x1 (floored). Correct.
- `GridFor`:
  - n ≤ R*C gives rows = ceil(n/C) ≤ R and cols = ceil(n/rows) ≤ C, so no zone is smaller than the smallest tile. Correct.
  - n=0 gives {1,0}, the same as at the base, and no caller reaches it. Correct.
- `homeIn`:
  - Home "" → "".
  - Id still present → that id.
  - Id gone, name unique → that desktop. Name duplicated → falls to position.
  - HomeNumber 0 is guarded; HomeNumber past the last desktop → "".
  - Correct.
- `setHome` with a desktop missing from the list → id only, name and number cleared. Correct for every caller, since each passes a desktop that its list holds.
- `wantsNewHome`, with 3 desktops: HomeNumber 5 and unresolved → true; HomeNumber 2 → resolves by position, so false. Correct.
- `missingDesktops(3, 4, …)` → positions 3 and 4, each named from the alphabetically first entry that remembers that position. Correct.
- `Plan`:
  - Home past the last desktop → Create.
  - `next` from the last desktop → Create at len.
  - No desktops at all → Create at 0.
  - Home full → overflows to a later desktop.
  - Every desktop from `start` to the last full → Warning, and no desktop is created. **Finding 1.**
  - `desktops[start]` in the warning is always in range: `start == len` returns earlier.
- `hubWindowsOn` with a foreign window and an other-worktree window → only the hub window counts. Correct for the per-hub reading.
- `StandInAnchor`:
  - Parent window on one desktop → that desktop.
  - Parent window on all desktops → parent's home.
  - No entry → current desktop.
  - Correct.
- `placeLocked`:
  - Known parent on a gone desktop → stand-in anchor, fallback. Correct.
  - Unknown parent before the deadline → again. Past the deadline → stand-in. Correct.
  - Create, then re-query (after=now, so the cache is bypassed), then place. Correct.
  - Create a second time → non-transient error. Correct.
  - `CreateDesktops` fails → returned as non-transient, window left where it opened. Consistent with the "fail as before" design.
- `needsAnchor`: home resolvable or creatable → false. Correct.
- `Place` retry loop:
  - `transientError` is a value type with an embedded error, and `errors.As(…, new(transientError))` matches it. Correct.
  - `lockBudget` resets per attempt; `parentDeadline` and `created` persist across attempts. Correct.
  - Cancel during the retry pause → the next attempt fails on ctx and the loop breaks on `ctx.Err()`. Correct.
  - `errScriptLockBusy` from `Query` in `awaitWindow`, or under the lock, is not transient, so there is no retry. **Finding 2.**
- `WhenPlaced`: runs only when `run.placed` and ctx has not ended, before `afterPlace`. Correct.
- `reportUpdateFrom` `HomeGone` (`homeOf` == "") with mode off and a home past the last desktop → that home is cleared, the same as for a gone id at the base. Correct.
- `updatePlaces` write-back runs after the prune and before `rehome`/`renumber`, so the raw `Home` ids that `rehome` compares are already current. No order-key collision. Correct.
- `recordRetiled` → `setHome` with a list of the one member's home → id, name and position. Correct.
- `planRetile`: the `desktops[IndexFunc]` index is safe because `leftReason` has already excluded `homeOf` == "". Correct.
- `lockPlacements` and `queryTiling`: busy → error; no per-desktop tiling → error; missing output → error. Correct.
- `Regrid`:
  - Gone desktop → nil.
  - No members → nil.
  - Unsettled, off or mode-error windows keep their zone after the members via `otherWindows`; minimized and foreign windows get none.
  - Standing grid → no apply.
  - Correct.
  - Lock busy → error. **Finding 3.**
- `RegridAfterClose`:
  - Back-off 1, 2, 4, 8, 8 seconds. Correct.
  - Cancel → ctx error. Correct.
  - Entry taken by a newer window, or pruned → logs, no regrid. The old window's desktop keeps a stale grid. **Finding 3.**
- `SpawnWatch`: Detach (`Setsid`) → Start → `ChildRecord` → Reap → Register under `HubOwner`. Mirrors `Spawn`. Correct, apart from **Finding 4**.
- `regridAfterWindowCloses`: resolves its config and runner once, before a wait that can last days. The mode is read per call; the min tile sizes are fixed at spawn. Acceptable.
- `DesktopsScript`, `CreateDesktops`, `desktops.js`: emits only `desktop` and `end` lines, which `ParseQueryReport` knows. An empty name becomes "Desktop N". Correct.

**Findings**

1. **MEDIUM, design**, `internal/kwinplace/planner.go:203`. When the run desktop is full and is the last desktop, `Plan` returns "every desktop from X is full" and creates no next desktop. The window stays where it opened, on the active desktop (B2). This contradicts the added decision (4), "goes on to the next desktop", and the entry's "A run window always goes to its beam's run desktop". `start == len(desktops)` creates a desktop (planner.go:178-180), but overflow past the last one does not. `flow_test.go:459` `NoRoomAnywhereReleasesTheLock` pins the warning.
2. **MEDIUM, design**, `internal/kwinplace/flow.go:237-239, 283-285`. A busy script lock (`errScriptLockBusy`, runner.go:55, 222-223) from `Query` in `awaitWindow` or in `placeLocked` is not wrapped as `transientError`. That placement is not retried and the window stays on the active desktop. The case is likely when `lym machine start` opens many windows at once that all poll `Query`. Only window-not-shown (flow.go:235) and placement-lock-busy (flow.go:261) are retried.
3. **LOW, design**, `internal/kwinplace/watch.go:191-196, 210-213`. Two close-watch paths leave a stale grid, with no retry, only a log line (watchwindowchild.go:44):
   - When the placement lock stays busy past 120 s, the regrid fails.
   - When the worktree's entry has taken a newer window while the old one was still open, the old window's close regrids nothing.
4. **LOW, design**, `internal/kwinplace/child.go:43-62`. The watch is a child of the placement child until that process exits after the window command. `runproc` end walks descendants of a record (end.go:388, 402). A run that ends while the placement child is still running its window command can therefore end the hub-owned watch along with the run. This goes against the doc's "the end of a run leaves it to see the run's window close" (child.go:41). I did not read how end.go walks descendants (by process group or parent pid), so this finding is unconfirmed.

**Tool calls**

- `sed internal/kwinplace/places.go:240-330` and grep for `RecordReport`/`updatePlaces` callers: my context had only the diff hunks of `updatePlaces`, not the full ordering of the write-back, `rehome` and `renumber`.
- grep `descendant` in `internal/runproc/end.go` and `Detach` in `internal/proc/proc_linux.go`: needed to check whether a run's end reaches the spawned watch, which my context did not show.
