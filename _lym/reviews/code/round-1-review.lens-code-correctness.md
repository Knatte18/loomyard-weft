```yaml
lens: code-correctness
outcome: reported
```

I reviewed the correctness of every function and branch the diff adds or changes, running one concrete case through each.

**Function or branch, the case I ran, and the verdict**
- `recaptureAfterTheMerge`, aheadawait: a second upstream commit on the merge hub, then `MergeParent` returning `landed`. Correct.
- Broker-run table, `wantAnyOf` empty and `wantNone` set: a relaunch with a missing strand. The empty `wantAnyOf` is skipped and the `wantNone` check runs. Correct.
- Broker-run row order: the relaunch row's batten seed is still in place when the reset row runs. Leaked state; finding 1.
- `aBatchLandsItsRuns`: the lock holders, landings, leader and member assertions run as before. Correct.
- `clearQueue`, with no entries and with N entries: on error it fails through Fatalf. Correct.
- `aRunLandsAlone` and `aFailedBatchBisects` start with `clearQueue`, which removes the entry for "three" that the batch phase left. Correct.
- `aPullRequestLandingKeepsItsIndexRow`: `clearQueue`, then a pusher pass, then the landing. The `entryAtLanding` check holds because the phase removes the run's own entry first. Correct.
- `aFailedEntryRemovalKeepsDone` on "fourth": the entry check is meaningful only because the PR phase's `clearQueue` runs first. If a `-run` filter skips the earlier phases, the entry the bisect phase left satisfies the check vacuously. Finding 4.
- `TestFinalizeQueue_RunsLandOverOneHub` runs the phases in a fixed order, and the read-only phase is last. Correct.
- Local landing's merged transient step: the pre-merge, the transient stop, the unchanged-prime check, then Done with nothing new merged. Correct as written. Its coverage is the handler's question.
- Local landing's hold step and owed-chain step, re-keyed to "two": `records["two"]` is set before the hold step's checkpoint commit. Correct.
- `lintStepParentMerge`: two merges, then the uncommitted growth. The base is the merge base and the expected cut is 20. Correct.
- `lintStepTestTiers`: the uncommitted break, then an unreadable base. Correct.
- The notice-seam guard step: a paused pair with an unreachable origin. It is the last step, so the origin URL left changed does no harm. Correct.
- The parent-push beam step and the pruned and behind steps on the template pairs "three" and "four": the board entries come from the fixture. Correct.
- The pusher board-push step: `t.Cleanup` restores the origin URL. The owed commit stays, which the later steps do not read. Correct.
- PR-review mail, merged row: with `reviewWakes` = 3 and the mailed head cleared at sleep 1, the gate runs 2 times and does not run on wake 3. That still asserts once per head. Correct.
- `readsSeedBoard`, `readsAheadCheckStep` with "peer" as the dependency, and the board's HEAD subject after `SetAheadOf`. Correct.
- `readsGatherRunsStep`: peer has no status file, then a paused status file. The expected lists are `[running]`, then `[running, peer]`. Correct.
- `readsPeersStep` removes the empty-recipe seed, so later steps read peer as a plain pair. Correct.
- The note filer moved into the serial records test and called with `hubPath`. Correct.
- Resume refusal, then bootstrap heal on one pair: the heal relies on the first subtest's `seedGoDriverRun`, so it cannot run alone. Order dependence only, with no wrong result.
- `runStandInShuttleRuns`: four scenarios run one after another on one pair. Correct as written; tier2 has not run it.
- The step-verbs "loom resume names a status strand it cannot replace" step: the test forces `StateBlocked` itself and assumes the failed replace adds no second status strand. Not verified; finding 3.
- The runs-strand start in `runLLMSeededStart`, a second `loom start` over an already-started llm run: not verified, since tier2 has not run.
- `driverShuttleConfig`: the liveness `Replace` silently does nothing if the template drifts. Finding 2.
- `TestLoomVerbsOverABadReedPair`'s single start: correct, and the trailer names what was dropped.

**Findings**

1. **LOW** · design · `internal/loomcli/brokerrun_integration_test.go:87-97`
   The relaunch row's `prepare` writes a batten seed and never removes it. The `ResetWithHeadOnAnotherBranch` row then runs over a seeded pair, so the doc's "The pair holds no loom run" (line 133) is false for it. Its refusal is no longer checked on a pair with no loom run.
   Evidence: `brokerrun_integration_test.go`, the `RelaunchInAPairOfAnyRecipe` prepare at lines 87-95, the reset row at 97-102, and the loop at 104-111.

2. **LOW** · design · `internal/loomcli/smoke_driverstrand_test.go:117-118`
   The `liveness_every_n_polls: 10 ` replacement is not asserted present the way the timeout key is. On template drift it does nothing, and the driver-bootstrap test then silently waits ten polls, which is the slowdown the comment says the setting prevents. The doc's "asserted present before it is replaced" now reads as covering both replacements.
   Evidence: `smoke_driverstrand_test.go`, lines 107-118 in the diff (`cfg = strings.Replace(...)` with no `Contains` check).

3. **LOW** · design · `internal/loomcli/smoke_drivingsurface_test.go:254-299`
   After the unreplaceable-strand resume, the test kills the driver and writes `StateBlocked` itself. So the wake path in the follow-off resume comes from test-written state, not from the state the step verbs leave. The follow-off step's `len(stale) != 1` Fatal also assumes the failed replace added no second status strand. Neither was seen passing, since tier2 has not run.
   Evidence: `smoke_drivingsurface_test.go`, lines 276-298 and 309-312.

4. **NIT** · design · `internal/loomcli/finalize_queue_integration_test.go:505-520`
   The "entry left by the failed removal" check is meaningful only because an earlier phase's `clearQueue` removed the "fourth" entry the bisect phase left. Run alone through `-run`, it passes vacuously on that leftover entry. The phase does not clear the queue itself.
   Evidence: `finalize_queue_integration_test.go`, lines 505-520 and the `clearQueue` at 144-156.

Tool calls:
- `sed` of `brokerrun_integration_test.go`, lines 25-52 and 96-116: my context lacked the `runBrokerRun` helper and the loop that fills the request's worktree fields and runs the reset row.

I created no throwaway repositories.
