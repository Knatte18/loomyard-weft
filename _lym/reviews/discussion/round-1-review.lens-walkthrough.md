```yaml
lens: walkthrough
outcome: reported
```

Task: run each decision's mechanism end to end on one concrete case and report where the handed data or the end state misses (walkthrough lens).

**List: decision, case used, purpose met or not**

- **D1**, `settleClaim` tabled with no extraction: met. It is already pure (`internal/pairteardown/claim.go:43`).
- **D2**, a listed deletion that alone guards a risk is kept and named: met. The "unreached rule keeps one table" half fails under D7.
- **D3 step 1**, cap zero and a gate that prints a failed tier summary: met. `Spent 0 >= 0` leads to `endSpent`, then `HaltFixerSpent`. `endSpent` needs no `TaskHead`.
- **D3 step 2**, a passing gate that leaves a stray file: met. `gate.clean` "after the verify" stops it.
- **D3 step 3**, a wrapper acting on the second fetching tips read: met. With no upstream, both merges take the local tip, so the second one brings the new commit in.
- **D3 step 4**, a diverged parent: not met as written (finding 1).
- **D3 step 5**, a stop after merge-in, `notes.txt` added behind the stop, then a resume: met. That resume ends Stuck on `notes.txt`, so landing needs a later call. The existing seams suffice.
- **D4 removals**, a landed pair with claim, ledger entry, account row, run mail and a cancelled record: met except for run mail (finding 2).
- **D4 refusals**, a run lock that stays held: met. The wait is 2 minutes, but the flow already uses `SetSleepForTest`.
- **D4 loop mark**, `release(true)` keeps the mark while the worktree stands: met.
- **D5**, `add` adopting an origin pair inside `TestCommand_PushAndSyncFlow`: met if it is placed before `WithPushesSkipped`.
- **D6**, only the `CodeHasOrigin` assignment goes: met.
- **D7**, the health table judged by the "unreached" rule in C1: not met (finding 3).
- **D8**, `TestPush` after `Push` is gone: met. Its `PushRebaseFree` steps can be seeded by `PushRebaseFree`.
- **D9**, removing the dead push code, then `pushSleep`: met. The exhausted-retry test is the field's only user in tests.
- **D10**, a `beam.account` key for a beam and for a task: met. The snippet's inputs suffice.
- **D11**, L1 lands steps 1 to 3 and must delete what they replace: not met (finding 4).
- **D12**, a whole-package tier1 run and then the `package_costs` row: met. `measured` identifies the run.

**Findings**

1. **MEDIUM, design. Location: `decision-record.md`, D3 step 4.**
   - Summary: a diverged parent does not stop the landing "before any merge", and undoing the parent's state does not undo the step.
   - Walk: the lock-free pass runs first. For a diverged parent, `parentMergeTip` returns `tips.Upstream`, and that tip is merged into the task branch. Only then does `syncParent` stop under the lock. The task pair now holds the upstream-only commit.
   - The record undoes "both states", meaning ahead and diverged, and says nothing of the task branch. If a later step lands that pair, the foreign commit is squashed into the parent.
   - Fix: say "before any parent-side merge". Also reset the task branch, or give the step a pair that no later step lands.
   - Evidence: `internal/landingshed/parentmerge.go:80-103` (the Diverged case returns `tips.Upstream`), `internal/landingshed/finalize.go:481` and the `Call` loop (`mergeUnlocked` before `landUnderLock`). `TestFinalize_LockFirstAndFastForward` in `finalize_test.go` wants "the lock-free merge-in alone".

2. **MEDIUM, design. Location: `decision-record.md`, D4, `TestRun_RemovalsEndTheSessionAndRemoveThePair`.**
   - Summary: the flow cannot show that run mail is gone with what it has.
   - Walk: `Teardown` drops mail only through a process-wide dropper. Production installs it from `cmd/lym/main.go` through `orchcli`. In this package's tests, only `runmail_test.go` installs one, and those are fakes. That test is on the Goes list. With no dropper installed, the drop does nothing, so posted mail would still stand.
   - A recording dropper would be a new imitation of another module, which the record's own `PATTERN-test-stand-ins` constraint bars.
   - Fix: either say the step installs `orchcli.InstallRunMailDropper` over a real creel journal, or move run mail to the "nothing in its place" list.
   - Evidence: `internal/pairteardown/runmail.go:20`, `internal/orchcli/runmail.go:18-33`, `cmd/lym/main.go:287`, `internal/pairteardown/runmail_test.go:27,52`.

3. **MEDIUM, design. Location: `decision-record.md`, D7 "Goes, unless", with D5 and D11 (C1 and F2).**
   - Summary: the "no other test reaches it" rule gives a wrong answer for pair health, because parts that may run in parallel delete the test it would rest on.
   - Walk: C1's writer asks what reaches `JudgePairSync` and the pollution verdicts. The caller is `fabricengine`'s `Status`. A search of `internal/fabricengine`'s tests for status calls found none. The `fabriccli` steps that run `status` and assert pollution are in `TestCommand_CleanHubScenario` and `TestCommand_MergeScenario`, so C1 may drop the health table as reached.
   - F2 deletes both scenarios, and D11 lets the packages run at the same time. The pollution verdict then has no test. For `status`, only `StatusPrintsOutstandingFailedPushes` remains, which is about failed pushes and is not named as kept.
   - Fix: settle each "unless" group in the record, counting only tests that survive D3 to D8.
   - Evidence: `internal/fabricengine/status.go:103,108`, `internal/fabriccli/cleanhub_integration_test.go:192,214,425-486`, `internal/fabriccli/mergescenario_integration_test.go:184`, `internal/fabriccli/pushsyncstatus_integration_test.go:95`.

4. **MEDIUM, consistency. Location: `decision-record.md`, D11 (L1 to L3, T1 and T2), against D1, D3, D4 and the third acceptance criterion.**
   - Summary: the parts table splits a broad step from the narrow rows it replaces, which the record itself forbids.
   - Walk: L1 adds the real-gate steps. D3 trims `TestFinalizeVerify_DirtyTreeHalts`, `TestFinalizeVerify_RetryMergeInIsBracketedAgain` and `TestFinalize_PreVerifiesWhileAnotherRunHoldsTheLock` to "what steps 1 to 3 do not reach". D11 gives verify to L2 and pre-verify to L3, and L1 takes only tests "no later part names". L1 therefore lands the steps while the replaced rows stand.
   - T1 and T2 split the same way. T1 adds the ledger and claim assertions, while the ledger and claim rows of `TestTeardown_CallSequence` go in T2.
   - By D11's own text, "a part that adds a step and leaves the narrow test for later is not done", so L1 and T1 can never be done.
   - Fix: move those rows into L1 and T1, or state the exception in D11 and the criterion.
   - Evidence: `decision-record.md` lines 148, 216, 442-447, 458-459, 519-520.

**Tool calls**

1. `internal/landingshed/finalize_integration_test.go`, `newFinalizeAt` and the leftovers test: my context held only a summary of them.
2. Callers of `InstallRunMailDropper`, the run-lock wait bound and `EndSession`: not in my context.
3. `fabricengine` callers of the D7 health and add rules, its tests' use of status, and `endSpent`: not in my context.
4. Callers of `parentMergeTip`, and `Finalize.Call`'s pass order: not in my context.
5. `internal/pairteardown/export_test.go`, the sleep seam in the tier2 flow, and `internal/orchcli/runmail.go`: one hop beyond call 2.
6. `internal/fabricengine/status.go` and the tests that reach it: one hop beyond call 3.

I created no throwaway repository.
