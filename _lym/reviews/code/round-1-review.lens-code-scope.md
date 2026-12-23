```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff `2952f3fa8..HEAD` to the Goal points and the added entry.

## List: change → decision

| Change | Traces to |
|---|---|
| `finalize_stand.go`, with its fields and hooks in `finalize.go` (`stand`, step 1c1, `waitBehindQueue`, `stood` reset) | G1, PR landings and unjudged fixer changes |
| `othersQueued` / `leadsBatch` return the queue read's error (`finalize_queue.go`, `finalize_batch.go:278-281`) | G1, failed queue read (finding 1) |
| `queuedMember` extracted from `takeBatch` | Forced by G1: second call site |
| `finalize_outage.go` (`gateUntilJudged`, backoff, lock recheck, `gateAlone`); `chainGateReruns` and the `batchGateNoFailingRun` verdict removed; `gateStop` narrowed | G2 |
| Bisection prefix gated again too | G2, "Hold the parent lock through a farm outage" |
| `holdPlace` (replaces the hold in `haltNoFailingRun`) | G2, existing behaviour moved |
| `tellOutage` notice | Forced by G2: nothing halts any more, so nothing else tells the orch |
| `runsDue` counts a held entry with a live owner as queued | Forced by G2: a live run's entry can now be held |
| Place claims in `landingshed/doc.go`, `landingqueue/doc.go`, batch gate header | G2, asked by name |
| `queue.go` `Held`, `deps.go` `Notify`, `handback.go` comments; `docs/gate-farm.md` | Forced by G2 |
| `FirstTip` in `shedrun/landing.go` and `landingrecord.go`; `ownLandingCommit` comment | G3. One optional field and one changed read is a fair "smallest change" |
| `finalize_moved.go`; `fixFailure` in `gateAndFix` and `failAsCulprit`; `fixerEndParentMoved`; `movedMerges`; `finalize_preverify.go` `lockFreed` handling | A1 |
| `docs/overview.md`, `PATTERN-landing.md`, `PATTERN-daemon-wakeups.md`, `cmd/lym/daemonwakeups_test.go` | Forced by G1, G2 and A1 |
| Shortened doc comment of `Call` in `finalize.go` | Forced: the function changes, and the repo's comment rules ask that such a docstring be rewritten |
| Fixer loop variable rename (`a715c64f3`) | Forced by a guard over A1's code |
| Test edits and `finalize_stand_test.go` | Forced by G1, G2, G3 and A1 |

No change traces to nothing.

## List: decision → changes

- **G1, PR landing** (`mayLead`, `landsAtOnce`, `dropsBeamRecord`): built, by waiting.
- **G1, unjudged fixer change** (`decideLead`): built, by waiting.
- **G1, failed queue read**: changed, but to neither option the goal gives (finding 1).
- **G2, drop the cap and gate the same chain again under the mark with backoff**: built.
- **G2, lone gate under the lock**: built, in `gateAlone` rather than `gateStop`.
- **G2, hold the lock through an outage**: built for every gate under the lock. The gate after a fixer's turn still halts, but `runFixer` has freed the lock by then (`finalize.go:1206`).
- **G2, reword the place claims**: all three places are done.
- **G3, own landing commit**: built.
- **A1, merge a moved parent before a fixer spawn or re-prompt**: built, except one spawn path (finding 2).
- **A1, bounded and counted apart from attempts**: built (`movedMergesBeforeFixer`, `fz.movedMerges`). The uncharged re-prompt is not a free turn, since each spawn charges its own (`fixerrun.go:209`).

## Findings

1. **LOW, `decision`**, `internal/landingshed/finalize_queue.go:341`
   - **Summary:** a failed landing-queue read ends the call in an error. Goal 1 gives two choices for this path: "Take such landings into a batch, or have them wait behind the queued runs".
   - **Effect:** the run no longer lands alone, so the harm the goal names is gone. One unreadable queue read now stops the landing instead of being retried or waited out.
   - **Evidence:** `finalize_queue.go:341`, `finalize_stand.go:92-95` and `:132-135`, `finalize_batch.go:278-281`. `summary.md` states the behaviour but does not say that it is outside the two options.

2. **MEDIUM, `scope`**, `internal/landingshed/finalize.go:1322`
   - **Summary:** one path still starts a fixer on a failing gate without merging the moved parent first, against A1's "The fixer starts only when the gate still fails on a tree that holds the current parent".
   - **Path:**
     1. A fixer's turn leaves the gate failing with the parent moved, so the session ends `fixerEndParentMoved` (`fixerrun.go:492-494`).
     2. `runFixer` calls `judgeFixerChange` before `endPassForParent` (`finalize.go:1234-1237`).
     3. If the change is over the size caps, a fix review runs on it. A rejection calls `runFixer` directly (`finalize.go:1317-1322`).
     4. `runFixer` spawns a new fixer with no moved-parent check and sets `movedMerges` to 0 (`finalize.go:1218`).
   - **Effect:** a review round and a fixer turn can go to a failure the parent has already fixed. It needs an over-cap change and a rejected review, so it is narrow.
   - **Also:** neither the "Moved parent" bullet in `PATTERN-landing.md` nor `summary.md` mentions this exception.

## Tool calls

1. Decision record, diff stat, and zero-context diffs of `finalize.go`, `finalize_batch.go`, `finalize_queue.go`, `fixerrun.go` and `handback.go`: my context held only a summary, without the goal's hunks or line numbers.
2. `finalize_stand.go` and `finalize_outage.go`: the summary lacked the text and line numbers.
3. Diffs of the docs, pattern, queue, record and batch gate files, plus `finalize_moved.go`: same reason.
4. `fixerrun.go` `judge`, the attempt-charging sites, `finalize.go:1118-1330` and `summary.md`: needed to check how turns are charged and which paths reach a fixer spawn.

I created no throwaway repository.
