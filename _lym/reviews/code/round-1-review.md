---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/pairteardown/handover.go:303
    summary: The HandOverOwnedElsewhere doc says BackoffSleep serves every push of the hand-over, but HandOver never reads it and the owner archive tag pushes still sleep for real.
    fix: "In the doc comment of HandOverOwnedElsewhere in internal/pairteardown/handover.go, replace the line \"Of push it reads only BackoffSleep and Notifier, which serve every push and notice of the hand-over.\" with \"Of push it reads only BackoffSleep, which serves the pushes of the owed commits, and Notifier, which serves their failed-push notices and the hand-over notice.\" Change no code: HandOver passes only Notifier into fabricengine.HandOverRequest, and archiveOwnerTip in internal/fabricengine/ownerarchive.go calls pushArchiveTag with a nil sleep."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/pairteardown/handover_integration_test.go#TestHandOverOwnedElsewhere
    summary: No test pins that RunPush.Notifier, which PushRun now sets on SyncOptions, carries a failed push's notice.
    fix: "In the AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark row of TestHandOverOwnedElsewhere, take notify, lines := recordNotices(), call handOver(f, pairteardown.RunPush{Notifier: notify}), and assert that *lines holds exactly one line and that it names the prime records branch the push failed on. Unverified: the class the pre-receive decline is recorded under. If that class is a deferred one, recordPushFailure mails nothing, so put the assertion on a row whose push fails under a class that is not deferred."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/boardengine/ownerset_integration_test.go:387
    summary: "The new backoff-sleep seams are passed only as no-ops, so dropping the wiring of OwnerRequest.BackoffSleep, Config.BackoffSleep, HandOverOwnedElsewhere's BackoffSleep or the takeover pass's Notifier breaks no row."
    fix: "In TestSetOwners/Refusal_TransportFailureAtPush (internal/boardengine/ownerset_integration_test.go) and TestBoard_SetStatusPushed/UnreachablePushKeepsTheCommitLocal (internal/boardengine/statuspushed_integration_test.go), replace func(time.Duration) {} with a sleep that appends each delay to a slice, and assert the slice equals []time.Duration{time.Second, 2 * time.Second, 4 * time.Second}, the schedule the change description quotes. In TestHandOverOwnedElsewhere/AFailedPushReturnsItsErrorAndWritesNoArchiveTagAndNoMark, pass a recording sleep in place of skipBackoff and assert it was called at least once; the rejection retry's exact schedule is unverified. In the APrimePushHandsTheTakenOverRunOverAndLandsTheOthersCommitsInOrder row, keep runPrime's recorded lines instead of discarding them and assert one hand-over notice naming the taken-over run."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger blast radius names only pairteardown, but the diff also changes boardengine's owner and pushed status writes, fabricengine's hand-over notice and the hand-over callers in battencli, beamcli and loomcli.
    fix: "In the ## Merge danger section of _lym/landing/summary.md, change the Blast radius line to name boardengine (SetOwners and Board.SetStatusPushed), fabricengine (HandOverTips' hand-over notice), pairteardown, and the hand-over callers in battencli, beamcli and loomcli. Keep the two-way door: the diff changes no record format or config meaning and pushes nothing new."
---

### [MEDIUM] The HandOverOwnedElsewhere doc overstates what BackoffSleep reaches

**Location:** `internal/pairteardown/handover.go:303`

**Issue:** The new doc line says BackoffSleep and Notifier "serve every push and notice of the hand-over".
BackoffSleep reaches only the `PushRun` calls in `pushOwedRunCommits`.
`HandOver` copies only `push.Notifier` into `fabricengine.HandOverRequest`, which has no sleep field.
The owner archive tag pushes go through `pushArchiveTag(rec, dir, tag, nil)` in `archiveOwnerTip` (`internal/fabricengine/ownerarchive.go`).
That hands `gitrepo.PushWithRetryReasons` a nil sleep, which falls back to a real `time.Sleep` with jitter (`internal/gitrepo/pushretry.go:124`).
The code-correctness lens found the same defect and rated it LOW.
It is kept at MEDIUM because a caller reading this contract would expect a test of the archive retry to run without a real wait.

### [MEDIUM] The failed-push notice through RunPush.Notifier is untested

**Location:** `internal/pairteardown/handover_integration_test.go#TestHandOverOwnedElsewhere`

**Issue:** `PushRun` now sets `options.Notifier = push.Notifier` (`internal/pairteardown/handover.go:117`).
The `recordPushFailure` calls in `pushanchored.go` and `pushclassified.go` then mail through it.
No pairteardown row fails a push with a recording notifier and checks the notice.
The rows that record notices assert only the hand-over notice.

### [LOW] The backoff-sleep and takeover-pass seams are passed but never observed

**Location:** `internal/boardengine/ownerset_integration_test.go:387`

**Issue:** Every row that passes the new BackoffSleep passes a no-op.
`runPrime` discards its recorder's lines.
If `SetOwners`, `SetStatusPushed`, `HandOverOwnedElsewhere` or the takeover pass at `internal/pairteardown/handover.go:142` stopped forwarding the seam, no row would fail;
the slow rows would only take about 7 s again.
The code-tests lens raised the board and hand-over halves as two MEDIUM findings and the takeover pass as a LOW one.
They are merged into one LOW finding because the only effect of a break is time, and the time is seen at once in the gate log.

### [LOW] The Merge danger blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The blast radius reads `pairteardown`.
The diff also changes `boardengine`'s `SetOwners` and `Board.SetStatusPushed` push options and `fabricengine.HandOverTips`' notice selection.
It also changes the `HandOverOwnedElsewhere` call sites in `battencli`, `beamcli` and `loomcli`.
The two-way door holds: no record format, config meaning or outward push changes.

## Rejected

- code-correctness F1, the same doc defect as F1: merged into F1.
- code-tests' three MEDIUM and one LOW findings on unobserved seams: the failed-push notice half is kept as F2, and the rest is merged into F3 at LOW.
- `PushRun`'s takeover pass carries `BackoffSleep` into `HandOver`, which never reads it: that is no defect, since it is harmless and matches `RunPush`'s shape. The false doc claim is covered by F1.

## Notes on the focus

- Parallel safety of the newly parallel rows: not a defect.
  Each row builds its own hub through `hubforge.CopyHub`, with its own runproc directory, locks and sleeper process group.
  No `InstallPushNotifier`, `t.Setenv` or `t.Chdir` remains in `internal/pairteardown`'s tests, and `TestMain` only sets up hermetic git and tmux isolation.
  Each `recordNotices` slice is appended to synchronously on the row's own goroutine.
- The rows that dropped `captureNotices` and now pass `RunPush{}` read the installed notifier, which is nil in this package's test binary.
  So they behave as before, and none asserted notices.
- The production callers pass `RunPush{}`, so they keep the real sleep and the installed notifier.
  `pushOwedRunCommits` sets the same `StatusPushLockWait` it set before.
- The new surface stays small: the diff adds two struct fields in boardengine, one field each on `RunPush` and `HandOverRequest`, and one parameter.
- The change description's timing figures and parallelism statement match the diff.
  `TestSetOwners` and `TestBoard_SetStatusPushed` each keep a `t.Setenv` row, at `ownerset_integration_test.go:687` and `statuspushed_integration_test.go:117`.
