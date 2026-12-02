# Land deploys after its push; a spent halt names the log it judged

Two landing halts sent the reader the wrong way.

## Land deploys only once origin holds the landed tip

The deploy refuses a HEAD that is not on origin's branch.
The Land row ran it as soon as the prime was pulled.
The landing pusher could still be waiting out its interval then, so the deploy failed and halted the run until someone pushed by hand.

Before the deploy, the row now asks the landing pusher to push at once and starts it when none runs.
It then polls, up to ten minutes, until origin's branch holds the prime's HEAD.
A tip still missing after the bound is Stuck with no deploy run.
Its way forward is to run the landing pusher with `--push-now` from the prime, mend what keeps the push from landing, then resume.
A deploy that fails while origin still lacks the tip waits for it the same way and runs once more.
A pause request seen during the wait is honoured like the row's other waits.

- `internal/battenshed/land.go`: `LandDeps` gains `LandedOnOrigin` and `PushLanded`.
  The pull and the deploy are split into `pull` and `deploy`, and `waitLandedOnOrigin` holds the wait.
- `internal/battencli/land.go` wires the seams.
  `LandedOnOrigin` reads origin's tracking ref with no network call, since the pull just fetched.
  It reads held when `FABRIC_SKIP_GIT` or `FABRIC_SKIP_PUSH` is set.
  `PushLanded` sets the push-now mark on the landing entry of the push ledger, as `lym loom pusher --landing --push-now` does, and restarts the landing pusher.
- `internal/fabricengine/warpforward.go` adds `Fabric.HeadOnOrigin`.

## A spent landing halt names the log of the verify it judged

When the merge fixer spent every attempt, the halt took its log path from the landing failure record on disk.
`recordFailure` returned without writing when it could not read the gate's tiers.
The record of an earlier failed verify then stayed on disk, and the halt named a log of a failure the fixer had already fixed.
The log of the gate call that ended the run went unnamed.

- The spent halts of the fixer run, Finalize and Parent-Align now take the log from the verify result just judged (`spentGateOf`), never from the record.
- `recordFailure` removes the earlier record whenever it writes none, so neither the fixer nor a later reader takes it for the current failure.
- When that log holds no tier summary line and no failed build line, the gate call ran no test.
  The halt then says so, and its way forward is to read the log and mend the cause it names, such as a gate config that would not load.
  Fixing the task branch would not help there.
  A failing test keeps the old way forward.
- `verifyGate.check` is gone, so every caller uses `checkResult`, which returns the judged result.

## Design decisions

- The deploy retry fires only when origin's tracking ref lacks the tip after the failure.
  The retry does not match the deploy's refusal text, which a different deploy command would not print.
- The wait bound and poll interval are the same as the dirty-prime wait's, ten minutes and five seconds.
- A gate call counts as having run no test when its log holds no tier summary line and no failed build line.
  A failed build is a failure the task branch can fix, so it keeps the old way forward.

## Tests

- `TestLand_DeployWaitsForThePush` covers each wait path: the push and wait, the bound, the retry after a failed deploy, a single run when the tip is on origin, a failed push request, a failed read and a pause.
- `TestFixerRun_Outcomes` gains a row that leaves a stale failure record and makes the tiers read fail.
  The halt must name the last verify's log, say the call ran no test, and must not name the stale log.
- `TestVerifyGate_CheckMapsVerifyResult` gains a row where a timed-out verify removes an earlier record.
- The Finalize gate fixture now writes a failed tier summary line instead of a bare `FAIL`, so its spent rows still see a test failure.

## Merge danger

**Door:** two-way
**Blast radius:** landing
