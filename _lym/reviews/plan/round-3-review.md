---
verdict: BLOCKING
prior:
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
  - id: F25
    status: resolved
  - id: F26
    status: resolved
  - id: F27
    status: resolved
  - id: F28
    status: open
  - id: F29
    status: resolved
    answer: "Settled by the added entry titled `Added after Discussion (parent, 2026-11-30): Tiers with memory_mb and --copies calls stay local until D11`."
  - id: F30
    status: resolved
  - id: F31
    status: resolved
findings:
  - id: F32
    carries: F28
    severity: BLOCKING
    class: consistency
    location: _lym/plan/07-farmserve-runs.md:97
    summary: "The `dialer.serve` row still races a few real seconds: it sets no timeout, grace or blocking command for its second run, so under the file-wide 1 s timeout and 2 s grace the run ends with a result before the test's cancel can land on a loaded machine, and the row expects an empty `FrameRunEnd`; the rows expecting a result under the same values have the same kind of bound"
    fix: "Card 7, `dialer.serve` row: give the second run's request a timeout and a grace of ten minutes each and a command that writes the marker file and then runs `sleep 600`, keeping the one-minute deadline for the empty `FrameRunEnd`. Give the passing `true` row and the `freeMB` 100 MB row a timeout and a grace of a minute each. For the `sleep 600` timeout-flag row, whose result must beat the session's overdue end by one 2 s grace, give the overdue end a wait of its own as a `runSession` seam field, nil meaning `time.After`, which that row sets to never fire; `Options.After` stays out of it. Unverified: that the changed rows still fail once the closed-stdin end or the runner's timeout is broken."
  - id: F33
    severity: BLOCKING
    class: design
    location: _lym/plan/09-farm-lease-socket.md:56
    summary: "D4 bounds a drain by the longest active run's timeout, but card 9 lets a run whose tree upload is still going hold the drain, and the `lym gate farm pair` that card 12 makes wait on it, with no bound at all"
    fix: "Card 9: when the listener starts draining, or while it drains, treat a run whose tree upload has not finished as not started, since the farm starts no runner before the tree ends: cancel it through `runRelay.cancel`, send its client the drain as a refusal, which card 9 already has `FarmLease.Run` return as `*FarmRefusal` and card 11 turns into a local run, and end the listener's read of that client so `runRelay.start`'s tree function returns. Rewrite the line 56 paragraph to that bound, say `FarmLease.Run` reads the socket while it writes the tree, and add to the `TestSocket` drain row a granted client whose tree function blocks until the test releases it, expecting the refusal and `Run` of the listener returning under a deadline of a minute. Unverified: that a farm which stops reading while still sending heartbeats cannot block the relay's `Send`, and with it the cancel; and that the widened row fails once the cancel is removed."
  - id: F34
    severity: BLOCKING
    class: consistency
    location: _lym/plan/09-farm-lease-socket.md:50
    summary: "The listener's drain loop wakes every second for the listener's whole life and never backs off, against the decision record's Constraint that long-lived loops in the server and listener back off while idle, and `PATTERN-daemon-wakeups`"
    fix: "Card 9: `drainWhen` waits through `Options.DrainAfter` from one second doubling to a named ceiling of eight seconds while `Draining` reports false and nothing changes, returning to one second on a change; the bullet it adds to `PATTERN-daemon-wakeups.md` says so. Where card 12's `TestFarmListenerStartsOnceAndDrains` would then wait up to the ceiling for the turned-off key to be seen, wake the loop on an `internal/fswatch` event too, never within a second of the previous read. Give card 12's drain wait in `startFarmListener` the same one-to-eight-second backoff and say it in its bullet. Unverified: that `internal/fswatch` can watch the files the hub's gate config and token are written to."
---

### [BLOCKING] The `dialer.serve` row still depends on a loaded machine being fast

**Location:** `_lym/plan/07-farmserve-runs.md:97`

**Issue:** F28's two named assertions changed, and the cancel row (line 96) is now sound.
The `dialer.serve` row states no request values of its own,
so line 86's timeout of 1 s and grace of 2 s apply: the runner ends the run at 3 s.
It also names no command beyond writing the marker.
The test sees the marker, sends `FrameRunCancel` and expects an empty `FrameRunEnd`.
A run that ended by itself or timed out first returns a non-empty result.
`PATTERN-test-speed` forbids a bound a loaded machine can reach.

### [BLOCKING] A tree upload leaves the drain unbounded

**Location:** `_lym/plan/09-farm-lease-socket.md:56`

**Issue:** D4's Bound reads "a drain lasts at most the longest active run's timeout".
The paragraph rewritten for F23 says such an upload "has no deadline of its own".
Card 11 starts the caller's deadline only after the tree function returns,
and card 7's overdue end starts with the runner, so no end bounds it.
Card 12's `startFarmListener` waits on that drain.
A drain already releases a granted lease whose client sent no run request,
and a run still uploading has started nothing on the farm either.

### [BLOCKING] The drain loop never backs off

**Location:** `_lym/plan/09-farm-lease-socket.md:50`

**Issue:** The decision record's Constraint says "Long-lived loops in the server and listener wake at most once a second
and back off while idle".
Card 9 reads `Draining`, which rereads the gate config and the token file, "once a second ... never faster",
for as long as the listener lives.
No card gives the listener's one timed loop a backoff.
The pattern background's Backoff bullet names only spawning and pane-capturing wakes,
and its list holds flat one-second loops, but the record's Constraint makes no such distinction for this loop.

## Focus verdicts

- **Runner ends (cards 6, 7):** clean exit, crash, cancel, overdue and lost connection all reach the group and env-entry kill
  before removal and release, the prebuild's group included.
  `WaitDelay` and the bounded result read cover an escaped holder of stdout or file descriptor 3.
  A process that clears its environment and leaves the group is the stated bound.
- **Ends before the runner (cards 7, 8, 9, 12):** each case now releases the lease, slot and directory.
  A stalled upload has no bound (F33).
- **Unpack and `git init` (card 7):** no entry found that writes outside `tree`.
- **No `go` on the farm (card 6):** a refusal, so no verdict and one local rerun, whether or not the request prebuilds.
  `runnerCrash` and `failedOnShortage` never see it.
- **RAM root in tests (cards 5, 12, 13):** the ambient capability and the `mountinfo` check hold on reading;
  no test was run, since none of these tests exists yet.
- **Test rows:** F32.
- **Local routing (card 12):** both extra conditions are licensed by the added entry, and no card still sends a memory cap.
- **Build identity (cards 3, 12):** `TestFarmRunMatchesLocal` plans it;
  `internal/buildvcs` imports the standard library only today.

## Rejected

Observed, but not raised, since each sits on text this round's fixes did not change or is below BLOCKING:

- Card 12's `TestFarmRunSeesTheWorktree` asserts the run directory is gone,
  but the RAM root is a tmpfs in the server's private mount namespace,
  so a check from the test's own namespace sees an empty directory either way.
  The implementer would have to read it through the server's `/proc/<pid>/root`.
- Card 2's `ls-files --cached` lists an unmerged path once per stage, and card 7 refuses a repeated entry,
  so a worktree mid-conflict always falls back to a local run.
- Card 12 writes the wait record with the farm's machine before it calls `farmLeaser`,
  while production's leaser is what reads the listener state that names the machine.
- With no session cap key sent, a carried-cap kill on the farm prints `CarriedCapKillLine` with an empty key name.
- Card 7's kill is one pass over `/proc`, so a process forked during the scan can outlive it.
