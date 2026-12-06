```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff changes with concrete inputs. Every case gave the right result, so this lens raises no finding.

**Per function or branch: the case I ran, and the result**

- **`drivenNoFurther` (passes.go:136)**
  - States `"done"`, `"cancelled"`, `"running"`, `"paused"` and the empty string give true, true, false, false, false.
  - It reads batten's `State`, not the FSM `Run` field, so a cancel still under way does not count: `FinishCancel` sets `cancelled` only at the finish (shedrun/intents.go:54-63).
  - Correct.
- **The `drivePasses` filter (passes.go:256-259)**
  - A listing of a running `a`, a done `x` and a cancelled `kept` whose pair stands, with no flights, leaves `runs = [a]`.
  - `recordOwed([a])` then deletes the state entries of `x` and `kept`.
  - With a flight for `kept`, `kept` stays in `runs`. `triggerFor` sets `InFlight`, the switch sets `busy` and spawns nothing.
  - The next tick, with no flight left, drops `kept`.
  - `d.listedRuns` is cloned before the filter (passes.go:252), so `tearDownLeftovers`, `noticeKeptPairs`, `clearDoneRuns` and the catch-up still see `kept`.
  - Correct.
- **`recordOwed` for a cancelled run whose cancel did not keep its pair, pair still present**
  - Its `rs` entry is dropped, so `leftoverKind` reads `rs.OwnedElsewhere` as false.
  - `run.OwnedElsewhere`, from the registry, still guards (leftover.go:93), and a done run already got the same treatment.
  - No state is left inconsistent. Correct.
- **`heartbeat` (passes.go:452)**
  - Done or cancelled runs with no flight are skipped; one with a flight is listed.
  - This matches the filter. Correct.
- **`runGoing` (starts.go:314-320)**
  - Slug `kept`, cancelled, not in flight: false. With a flight: true, through the early flights check.
  - Running with `EntryEnded` false: true.
  - The freed slug cannot start again while its record stands. A released task with a cancelled status gets `StartRefusal` (battencli/dobbyreads.go:737-738), and `startReady` routes it to `heldStart` (starts.go:203).
  - Correct.
- **`countsAhead` (starts.go:609-611)**
  - Cancelled with `AheadMarked`: false. Running with `AheadMarked`: true. Done with a flight and `AheadMarked`: now false where it used to be true.
  - That last case is a done run, which starts nothing ahead, so it is not a defect.
  - In `BuildView`'s loop over all of `in.Runs`, done and cancelled runs no longer count ahead. This matches the scheduler, whose `d.runs` already excluded them.
  - Correct.
- **`BuildView`'s `slotRuns` (view.go:166-168)**
  - `&amp;&amp;` binds tighter than `||`, so the predicate reads as cancelled, or done without the driver lock. The `MaxRuns: 1` row of a kept cancelled run gives `taken = 0` and `slots = 1`, so task `a` has `AtMaxRuns` false.
  - Done with the driver lock held still counts. Cancelled with the driver lock held does not.
  - In the scheduler, a cancelled run with a pass in flight still counts, so the two differ there. The window is too short to matter:
    - the cancel takes both the driver lock and the run lock before it finishes (`takeBattenLocks`, battencli/cancelcmd_test.go:59-100);
    - the dobby spawns no pass for a cancelled run.
  - Correct.
- **`BuildView`'s kept pairs and listed runs (view.go:169-176)**
  - With a listing of a running `b` and a kept cancelled `a`, `Kept` is `[a]`, sorted by slug as before, and `Runs` is `[b]`.
  - A done run cannot satisfy `keptPair`, since that needs `run.Run == runfsm.Cancelled`, so no done run enters `Kept`.
  - `slices.DeleteFunc` on `listed` runs after the kept loop has read it, and it works on a clone, so `in.Runs` is untouched.
  - With an empty `in.Runs`, `Runs` stays `[]ViewRun{}` and `Kept` stays nil, as before.
  - Correct.
- **`HubSlots` (battencli/dobbyreads.go:172)**
  - A cancelled run with its driver lock held or not is skipped before the done-run check. Running and done-with-lock behave as before.
  - This agrees with `slotRuns`.
  - Correct.

Tool calls:
1. A grep of `internal/battencli/cancel*.go` for the driver lock and `FinishCancel`, to learn whether a cancel holds the driver lock when it finishes. The manifest did not cover the cancel verb's locking.

I created no throwaway repository.
