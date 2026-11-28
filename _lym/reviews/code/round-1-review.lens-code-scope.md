```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the diff's changes to D1–D12 and the four added entries.

**Per change → decision**

| Change | Traces to |
|---|---|
| `internal/landingqueue`, `LandingQueueDirName` | D2, D6 backstop (card 1) |
| `WriteCommitTree`, `gitrepoPinnedRunBoundMethods` | D4 (card 2), forced pin |
| `landingchain.go`: chain, clean-merge read, guarded move, newest landing | D4, D6, D8 (card 3) |
| `detach.go`, `DetachMarkerName`, marker reads in `pusherreads`, `replay`, `pushclassified`, destructive-guard allowlist, fabricengine doc | D5 (card 4), forced |
| Lock-free gate and lost-race loop removed; rebase of the fixer baseline in `mergeUnlocked`; transient mark on the first fetch | D1 (card 5); the last two forced by removing the gate |
| Rewritten or deleted lock-free tests, fixture repairs | D1, added entry 4 |
| `batch_max`, `BatchSize`, retired key, template, recipe comments, `docs/overview.md` | D9 (card 6) |
| Queue join, outcome handling, held path, `recordLanding` base, `parentMergeTip` backstop | D1, D2, D6, D8, D10 (card 7) |
| `Shed.Restore`, `resumeRestore`, `detachedStop`, `landingBranches` on a detached HEAD | D5 (card 8) |
| `finalize_batch.go`: batch, gate, member judging, landing | D3, D4, D5, D6, D10 (card 9) |
| `memberLandingDeps`, `judgeOnlyReconciler`, `TaskHead` reads the branch ref | D5, D6 |
| Bisection and culprit path | D7 (card 10) |
| `queueBackstop` in fabriccli | D6 (card 11) |
| runpusher test moved to an external package | forced by card 11's import |
| Seam tables, envkit, `//lym:seam` markers | forced |
| Glossary, `PATTERN.md`, `pattern/PATTERN-landing.md`, landingshed doc | D11, D12 (card 12) |

I found no change that traces to no decision.

**Per decision → changes**

| Decision | Built by |
|---|---|
| D1 | cards 5 and 7; one document it makes stale is not updated (finding 1) |
| D2 | `landingqueue`, `joinQueue`, entry removal at Done |
| D3 | `takeBatch`, `leadBatch` |
| D4 | `BuildLandingChain`, conflict and held handling |
| D5 | detach verbs, marker, `gateChainCommit`, restore hook |
| D6 | `landPrefix`, `judgeMember`, `Backstop`, `queueBackstop` |
| D7 | `bisectBatch`, `failAsCulprit`, batch gate |
| D8 | `actOnOutcome`, `landHeld` |
| D9 | config changes |
| D10 | `joinQueue` skip, pull-request exclusion, member resolver |
| D11 | glossary line, verbatim |
| D12 | PATTERN line matches the declared text; background section and `doc.go` updated |
| Added 1 (session fakes) | built; one description is incomplete (finding 3) |
| Added 2 (real pair, no hand fakes) | mostly built; some rows still hand-write seams (finding 2) |
| Added 3 (acceptance tests in loomcli) | `finalize_queue_integration_test.go` |
| Added 4 (repair zero-lost-race fixtures) | `newFinalizeAt`, `readParentTipsAt`, owner and PR test fixtures |

**Findings**

1. **MEDIUM, consistency.** `contracts/orchrole/role-landing-halts.md:6` and the "main moves" sentence a few lines below still describe the removed flow.
   - They say Finalize "gates it with no lock held, then takes the parent lock" and that a moved main "makes Finalize merge and gate again, under the lock after a few such races".
   - D1 removes both, and the diff does not touch this file, which the orch role reads on a landing halt.
   - Evidence: `contracts/orchrole/role-landing-halts.md`, read whole; D1 in `_lym/discussion/decision-record.md`.

2. **BLOCKING, design.** `internal/loomcli/finalize_queue_integration_test.go` hand-writes seams that another module answers in production, against `PATTERN-test-stand-ins` and added entry 2.
   - `PullRequest.Mode` is replaced by a closure in `ARunWithNoQueueEntryTakesNoMember` (it counts reads and answers trail, then off), `ALeaderThroughAPullRequestTakesNoMember` and `AMemberWithAPullRequestRecordLandsAloneThroughIt`.
     Card 7 says to set `beam.pull_request` through `configengine.Set`, and the file's own `setMode` does that in other rows.
   - `AMemberWithALandBlocker` and `AMemberWhoseParentAnotherMachineOwns` return made-up `LandBlockers` and `ParentOwner` answers instead of provoking them through board state.
   - The session-fake exception in added entry 1 does not cover any of these.
   - Evidence: diff piece `019-internal-loomcli-part3.diff`, lines 148-168, 276-289, 388-392 and 401-418.

3. **NIT, consistency.** `internal/loomcli/finalize_queue_integration_test.go`, `TestFinalizeQueue_LandsABatch`'s doc comment names only the conflicting fast-forward row's shuttle as the stand-in exception.
   - `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch` also runs a fixer turn on `spentFixerSeats`: its gate fails on a detached HEAD, so the leader is the culprit and goes to its fixer.
   - Added entry 1 says the exception is named in each test's description.
   - Evidence: diff piece `017-internal-loomcli-part1.diff`, lines 890-947.

**Tool calls**
1. `grep` for lost-race and lock-free-gate wording across `.go`, `.yaml` and `.md`: the manifest held only the files the diff touches.
2. `cat contracts/orchrole/role-landing-halts.md`: the grep hit it, and it was not in the context.
