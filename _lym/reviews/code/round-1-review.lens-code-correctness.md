```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Cases run, one per function or branch:**

- **`mayBuildChain(builds, batchSize)`** (`internal/landingshed/finalize_batch.go:384`). Case: `batchSize` from `Config.BatchSize()`, which never returns below 1 (`config.go:97-103`). With batch_max absent (0), BatchSize returns 1, so builds 0 and 1 pass and build 2 stops: one build and one rebuild. With batchSize 2 the loop runs builds 0, 1 and 2, then exits to the "rebuilt as often as it may be" log and `return false, nil` (`finalize_batch.go:497-499`). That matches the old `builds <= BatchSize()` exactly. **Correct.**
- **`decideHandOff(pushSkipped, ledgerWired)`** (`finalize_handoff.go:20`). I ran all four inputs:
  - false, true: ledger, no done.
  - false, false: no ledger, no done.
  - true, true: no ledger, done.
  - true, false: no ledger, done.
  
  **Correct.**
- **The `pushParent` hand-off branch** (`finalize.go:1113-1130`). The old condition `PushSkipped || LandLocally == nil` equals `!(LandLocally != nil && !PushSkipped)`, which is `!handOff.ledger`. The inner `PushSkipped` check equals `handOff.writesDone`.
  - With LandLocally nil and pushes not skipped: it commits the records, writes no done and never calls the nil LandLocally.
  - With pushes skipped and LandLocally wired: it commits the records, then `markTaskDone`.
  - A `pushRecords` or `markTaskDone` failure returns its ending as before.
  
  **Correct.**
- **The `landPrefix` ledger loop** (`finalize_batch.go:945-956`). `decideHandOff(PushSkipped, true).ledger` equals `!PushSkipped`, the old guard. Under PushSkipped it writes no ledger landing and still calls `SetLanded`. A `WriteLedgerLanding` failure returns `failed(...)` before `removeMark`, as before, so the mark stands for the backstop. **Correct, behaviour unchanged.** The literal `true` only matters if WriteLedgerLanding could be nil. Per `deps.go:245`, a non-nil `MemberDeps` means it is filled, and a batch runs only with `MemberDeps` set (`finalize_gather.go:43`).
- **`newQueueTemplate` Build** (`finalize_queue_integration_test.go:370-385`). Case: a run with `extra` set, such as clash with `six.txt`. It commits `clash.txt`, then `six.txt` holding "clash's\n". The leader `six` lands `six.txt` holding "six\n", so clash conflicts, and the assertion `got != "six"` holds against git's trimmed output. A run with an empty `extra` makes only the work commit. The prime push before `AddPair` matches `runsHubRegistrations` (`runshub_helper_test.go:39-40`). **Correct.**
- **`newQueueHub`.** Case: a template with no runs gives an empty slugs list, and `newRegisteredRunsFixture` upserts no entries. `seedStencilCopies` into its own TempDir gives the same files as the old `stencilkit.Seed`, since both reach `SeedInto` (`stencilkit.go:26-39`). **Correct.**
- **`newRegisteredRunsFixture` and `newRunsFixture`** (`runshub_helper_test.go`). The split keeps the same body, and `newRunsFixture` passes its registration through. **Correct.**
- **`phase` with `pushParent` at step start.**
  - First step of each flow: the template already pushed the prime, so the push does nothing.
  - Lone flow's dropped step: the earlier landings are pushed, then the merge and `reset --keep HEAD~1` stay local.
  - Bisect culprit step: origin holds first and second before `pushUpstream` clones, so the upstream commit fast-forwards on origin and the locked sync finds no divergence. The old `addWorked` → `pushParent` did the same.
  
  A failed push fails the subtest through `q.at(t)`'s `t`. **Correct.**
- **`clearQueue()` without keep.** Case: an empty queue does nothing. The callers no longer pass keep slugs. **Correct.**
- **`enqueue` now always calls `SetOutcome`.** Its only caller passes `OutcomeLanded` and a commit (`finalize_queue_integration_test.go:625`). **Correct.**
- **`recordLandings` and `landedCommits`, trimmed.** `empty` and `sizes` had only removed readers, and RecordLanding and LandLocally still pass each call on. **Correct.**
- **The `AFailedEntryRemovalKeepsDone` ordering.** It chmods the queue branch directory to 0o500 and is the last step, so no later step writes the queue. **Correct.**
- **The bisect culprit step on `spentFixerSeats.onRun`.** Case: the fixer is reached after detached gate runs alone. `seats.runs == 0` fails loudly, and `atFixer[len-1]` is guarded by the `len(atFixer)==0` Fatalf before it. **Correct.**

**Findings:** none under this lens.

No throwaway repositories created.

Tool calls:
1. Read `runshub_helper_test.go` lines 30–95, stencilkit `Seed`/`SeedInto`, and the `enqueue` callers. My context lacked the base registration's Build, the stencilkit seed bodies and the `enqueue` call sites, and I needed them to compare the template build, the stencil source and the always-`SetOutcome` change.
