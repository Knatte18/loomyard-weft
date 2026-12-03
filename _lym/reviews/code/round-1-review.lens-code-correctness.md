```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes, with one concrete input each. All ran correctly, and I have no findings.

- **`callExit`** (`internal/gatecli/detachrun.go`)
  - Signal 15 with code 3 and the lease passed gives `{143, Abandoned}`, the same as the old `exitAfterSignal(caught, code)` at `run.go:991`, which returns 128+n.
  - Signal 0 with the lease passed gives `{1, Abandoned}`.
  - Signal 0 with the lease not passed returns the call's own code.
  - The abandoned line is still written only when the call was abandoned without a signal (`exit.Abandoned && signalNumber == 0`), as the old switch did. Correct.
- **`callFailures.addRun`** (`internal/gatecli/closing.go`)
  - A blocked run, then a second blocked run: the build is named once, the first failure's code is kept, and the call counts as judged.
  - A run that ran with code 0 adds nothing.
  - A crash with code 134 is recorded as unjudged.
  - The body matches the old inline code in `runTest` line for line. Correct.
- **`callFailures.addLint`**: with no earlier failure the code is 1 and the lint label is first; after a tier failure the tier's code is kept. This matches the old lint loop, including setting judged. Correct.
- **`runTest` after extraction**: the halt branch reads `failed.code` exactly where the old code read `code`. The `--stop-on-fail` branch's local `failed := runLabel(run)` shadows the struct only inside that block, so the struct is still used after it. The closing `code := failed.code` comes before `printNotRunTiers` and the exit. Correct.
- **`gateLoadRefusal`**: I checked all four steps and both error kinds, `ErrConfigAbsent` and other errors.
  - Each wording and each `loadErr` nil-or-err choice matches the old `loadGate` branches.
  - The old hub step tested `errors.Is` before `err != nil`. That gives the same result, because the new call is made only when `err` is non-nil.
  - A step of 4 or more falls through to the hub branch, but no such step value exists. Correct.
- **`dropUnconcernedWatched`**
  - Changes not read: it returns at once.
  - A dir in the unwatched list but not in the guards: `DeleteFunc(nil)` gives nil, the same as the old `leftOut[dir]` assignment.
  - Its argument `moduleRelative(root, sc.guardDir, sc.changed)` is unchanged. Correct.
- **`farmStatusOf`**: the body was moved unchanged and only its `(status, nil)` returns were dropped. The `farmStatus` error path still returns before the call. Correct.
- **`AwaitAnyEvery` and `awaitAny`** (`internal/shuttleengine/await.go`)
  - With cap 0 or negative, `remaining` is ≤ 0 and it returns as before.
  - `AwaitAny` still passes `pollFloor`, so its behaviour is unchanged.
  - The one caller, `front.run`, passes `frontPoll()`, which is never ≤ 0 (`detachfront.go:123`) and is `frontPollPeriod` = 1 s in production. The front's exit poll therefore stays at one second. Correct.
- **`slotPoll` plumbing** (`cli.go:122`, `run.go:172`)
  - Production `defaultDetachSeams` leaves `slotPoll` at zero, so `Pool.Poll` is 0 and `gateslot` uses `defaultPoll` = 2 s (`pool.go:276`).
  - The other pools, in cardverify, detachfront:297 and status, keep their default, so production is unchanged. Correct.
- **`gateVerbName` and `replayedBusyLine`**: moved verbatim. Correct.
- **`guardScanDir` and `scanGuards`**: moved verbatim except that the drop now goes through `dropUnconcernedWatched`, which is equivalent. Correct.

Findings: none.

Tool calls:
1. Read the `defaultDetachSeams` and `frontPoll` bodies, `newCommand`'s use of `seams`, and the pool setup in `run.go`, to confirm that production leaves `slotPoll` and the poll periods at their defaults. My context held only the `frontPoll` and `pollPeriod` grep lines.
2. Grepped `hubgeom.GateSlots(` in gatecli's production files, to see whether any other slot pool misses the new `Poll` setting.

I created no throwaway repositories.
