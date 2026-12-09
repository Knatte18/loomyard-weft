---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

Commits, in order: `runpusher` F1+F4, `gitrepo` F3+F5+F6+F7+F8 (with a comment-line follow-up and a package-doc and PushTag follow-up from the self-check), then one commit each for F2, F9 and F10.

- **F1** (`internal/runpusher/run.go`): `awaitInterval` fixes the round once from the entry read before the first wait (new `nextRound`) and returns once the clock is not before it.
  It re-reads the entry after each wait, honours a push-now mark, and recomputes the round only when `LastAttempt` or `IntervalS` changed.
  Test: `TestRun` row `AWaitEndingPastItsRoundStillEndsTheInterval`, with new `runFake.waitOvershoot`.
  Red-check: with the recompute made unconditional the row fails (`Run() = "", context canceled`; `waits = [47s 59.999s 59.999s 59.999s]; want [47s]`).
- **F4** (`run.go`, `recordAttempt`): `awaitInterval` returns the round it waited for (zero for a push-now mark); `pushUntilLevel` passes it to `recordAttempt`, which stamps `LastAttempt` with it, else with `deps.Now()`.
  Test: `TestRun` row `TheIntervalCountsFromTheRoundTheAttemptWaitedFor`, with new `runFake.pushTakes` (5 s) wanting a 55 s second wait.
  Red-check: with `LastAttempt = deps.Now()` the row fails (`waits = [1m55s]; want [55s]`).
- **F3** (`internal/gitrepo/pushround.go`): `pushInRound` passes the pause gate before it creates the directory and writes the request; the doc comment's second sentence is updated as proposed.
- **F5** (`pushround.go`): `runPushRound` resolves each request's source with `ResolveSHA` before batching; a failure is answered through the new `answerQueuedPush` and the request is left out of the batch.
  An empty source (a delete) is not resolved.
- **F6** (`pushround.go`, `push.go`, `doc.go`): `PushTag`, `DeleteRemoteBranch`, `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased` go through `pushInRound`.
  `roundRequest` gained `Lease`, the full `--force-with-lease=<ref>:<sha>` argument, and `pushRequests` places each request's lease before the URL.
  The `stale info` per-ref line of a leased delete or update inside a push of several was checked in a scratch repository: git prints `! [rejected] (delete) -> <ref> (stale info)`, which `pushedRefLines` keys by the ref.
  This is the unverified fact of the finding, now read.
  `PushTag` sends to the remote's resolved push URL, so a tag push shares a batch with a branch push to the same remote.
  The package doc's push-round bullet and `push.go`'s header name every push kind.
  The gate's boundary test `TestGitrepoBoundary_PinnedRunCallSites` (`cmd/lym/gitrepoboundary_test.go`) then failed, since the run-bound method set had changed.
  Its pinned list now holds `pushRequests` in place of `pushRefspecs` and drops `PushTag`, `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased`, which no longer call a runner; the test passes.
- **F7** (`pushround_integration_test.go`): `TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush` gained table fields `prepare`, `whileQueued` and `wantFailure`, and rows `ANonFastForwardRefHoldsBackNoOther`, `ABranchDeletedWhileQueuedHoldsBackNoOther` and `AnUnreachableRemoteFailsEveryRef`.
  Red-check: with F5's resolve step off and the no-line case off, the deleted-branch and unreachable-remote rows fail; with the client-side-rejection branch off, the non-fast-forward and declined rows fail.
- **F8** (`pushround.go`): `pushInRound` stats its request before it reads the outcome; a request gone with no outcome returns `gitrepo: the queued push <path> was dropped unanswered`.
  The review asked for a stat after the round; the stat comes first because a round writes the outcome before it removes the request, so a stat taken first cannot misread an answered push as dropped.
  No test: the finding asks for none, and no seam makes a round drop the holder's own request.
- **F2, F9, F10** (`pattern/PATTERN-lym-files.md`, `PATTERN-pair-remote.md`, `PATTERN-daemon-wakeups.md`): worded as proposed.

## Self-check

- fix-code-correctness, LOW: no test of a lease rejected inside a push of several: disputed, premise false (see below).
- fix-code-correctness, LOW: the pause gate now covers teardown pushes: disputed, premise false (see below).
- fix-proposal, LOW: the same pause-gate change: disputed with the entry above.
- fix-proposal, LOW: `PushTag` passes a remote name where a URL is queued, so it never shares a batch with a branch push: fixed; `PushTag` now resolves the remote's push URL.
- fix-consistency, MEDIUM: `internal/gitrepo/doc.go` still limited the round to plain pushes: fixed.
- fix-consistency, LOW: the comment at `internal/fabricengine/archive.go:25` may be stale: disputed, premise false (see below).
- fix-affected-set: no findings.
- Every fork returned a report.

## Disputed

- Self-check lease-test gap (fix-code-correctness): ground premise false.
  The `stale info` mapping is exercised by `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased` tests that now run through the round (`internal/gitrepo/deleteremotebranch_integration_test.go:135`, `:168`; `internal/gitrepo/push_test.go:358`).
  A lease line inside a push of several takes the same `pushBatch` default branch the non-fast-forward row pins (`pushround_integration_test.go`).
- Self-check pause-gate change (fix-code-correctness, fix-proposal): ground premise false.
  Every git network call already passes the pause gate before the change: `internal/gitexec/gitexec.go:260` calls `pauserecord.Network`.
  `pushInRound`'s `Admit` adds no new hold for these pushes.
- Self-check `archive.go:25` comment (fix-consistency): ground premise false.
  The comment is about `PushWithRetry`'s backoff schedule, which `pushInRound` does not change, and it says nothing of a lock or of the push going alone (`internal/fabricengine/archive.go:23-26`).

## Deferred

None.

## Rulings

None.
