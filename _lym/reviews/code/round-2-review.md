---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: awaitInterval fixes the round from the entry read before the first wait and moves it only when LastAttempt or IntervalS changes, so a wait ending past its round returns; the row AWaitEndingPastItsRoundStillEndsTheInterval drives a 1 ms overshoot and passes.
  - id: F2
    status: resolved
    answer: pattern/PATTERN-lym-files.md's Tracked-file locks section now places a push round's queued pushes and outcomes beside the push lock in the common git dir, where pushround.go puts them.
  - id: F3
    status: resolved
    answer: pushInRound calls pauserecord.Admit before os.MkdirAll and writeRoundFile, so a process the gate holds has queued nothing another round could send.
  - id: F4
    status: resolved
    answer: recordAttempt stamps LastAttempt with the round awaitInterval returns, so LastAttempt plus the interval lands on the next round; TheIntervalCountsFromTheRoundTheAttemptWaitedFor pins a 55 s second wait after a 5 s push.
  - id: F5
    status: resolved
    answer: runPushRound resolves each request's source and answers an unresolvable one alone before batching; ABranchDeletedWhileQueuedHoldsBackNoOther shows the other two land in one push.
  - id: F6
    status: resolved
    answer: PushTag, DeleteRemoteBranch, DeleteRemoteBranchLeased and UpdateRemoteBranchLeased all send through pushInRound, a lease travelling in roundRequest.Lease; a scratch run shows git prints a leased delete's stale-info line with its ref, so pushBatch maps it per ref.
  - id: F7
    status: resolved
    answer: Rows ANonFastForwardRefHoldsBackNoOther and AnUnreachableRemoteFailsEveryRef cover a client-side rejection and a no-line failure in a push of three, and assert neither origin nor refs/remotes/origin holds a failed ref's tip.
  - id: F8
    status: resolved
    answer: pushInRound stats its request before reading the outcome and returns the dropped-unanswered error once the request is gone with no outcome.
  - id: F9
    status: resolved
    answer: Both the rule line and the archive bullet now say the weft push goes with no code branch, the bullet adding that it goes in its repository's push round.
  - id: F10
    status: resolved
    answer: The daemon-wakeups entry for the pusher's interval wait now says each wait ends on the next push round, a first attempt's included.
---

No finding this round.
I read every prior fix's hunk against the code it changes and drove `TestRun` (tier 0) and `TestPushRound_SendsTheQueuedBranchesOfARepositoryInOnePush` (tier 1) through `lym gate test`; both pass.

## Focus answers

- `awaitInterval` with an overshooting wait: the round is computed once, so `!deps.Now().Before(round)` holds after a wait that ends past it.
  A first attempt and an overdue one both reach a push with no push-now mark.
  The fake's `waitOvershoot` adds 1 ms past each wait, and the row cancels after a fourth wait, so a re-rounding defect would fail it.
- `recordAttempt` stamps the round, not the clock after the push.
  `nextRound` then yields `round + interval`, itself a round, so a target that stays owed pushes once per interval, and a doubled interval stays on rounds.
- The round's request, outcome and temp files sit in `<common git dir>/lym-push-round/`, beside `lym-push-round.lock`.
  The branch's `PATTERN-lym-files` text names that place in its Tracked-file locks section.
- The request is written after `pauserecord.Admit`, so no other process's round can send a push whose process the pause holds.
- An unresolvable source is answered alone and left out of the batch.
  A request dropped as unreadable ends its holder with the dropped-unanswered error on the next pass, since the stat of the request precedes the outcome read.
- All four of `PushTag`, `DeleteRemoteBranch`, `DeleteRemoteBranchLeased` and `UpdateRemoteBranchLeased` join the round; no ruling narrows the goal.
  A scratch push of `:refs/heads/x` under a lease beside a plain ref shows git landing the plain ref and printing `! [rejected] (delete) -> x (stale info)`, which `pushedRefLines` keys by `x`.
  A plain delete prints `- [deleted] y` with no `->`, which `pushBatch` reads as landed, correct for a push git ran.
- In the integration test, a failed push returns from `pushPlainWithRetry` before `recordLandedPush`, so no tracking ref is written for it.
  The rows assert `refs/remotes/origin/<branch>` does not hold the failed tip.
- `PATTERN-pair-remote` and `PATTERN-daemon-wakeups` now agree with the round behaviour the diff adds.

## Observed, not raised

The incremental round takes new findings only at BLOCKING, so these stay out of the frontmatter.
They are named here for the parent and Finalize:

- `_lym/landing/summary.md` is stale against the F6 fix.
  Its design decision says leased updates, deletes and `PushTag` still push alone, while all of them now join the round.
  Its last test bullet names `pushRefspecs`, while the pinned method is `pushRequests`.
  Its Tests section also omits the rows added for F1, F4 and F7.
