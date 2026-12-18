```yaml
lens: code-correctness
outcome: reported
```

I reviewed the diff through the code-correctness lens and found no correctness defects.

**Each changed function or branch, the case I ran, and the verdict**

- **`TestBattenIntegration_Rows` group loop, `sharedHub` false, so `h` is nil:** I walked every step of TeardownRemote, TeardownLocal, RunShed and CommandRows. Every step but three is wrapped in `onOwnTaskHub`, which drops the nil and copies `taskHub`. The three unwrapped ones are safe:
  - `stepTeardown_AlreadyGonePairFinishesItsBranchDeletion` takes `_` and copies per row.
  - `stepCommandRows_ResumeAtARowAnOlderBinaryLeftStanding` takes `_` and copies per row.
  - `stepRunRowCommand_ReportsATimeoutAndAnExitCode` never reads `h`; it uses only `t.TempDir()` (`lifecycle_integration_test.go`, its body).

  Correct: no nil dereference.
- **Same loop, `sharedHub` true (SeedChild, FourRowRun, CreateRow):** the unwrapped steps still use their own slugs:
  - SeedChild: `batten-seed-agrees`, plus the steps that read the prime's committed records.
  - FourRowRun: `batten-four-row-&lt;recipe&gt;`.
  - CreateRow: `batten-leftover-branch` and `batten-incomplete-pair`; `stepRecordsPrimeRefusal` adds no pair.

  None of them reads a pair that an earlier step used to add. The DirtyPrime step still runs last. Correct.
- **`onOwnTaskHub(run)` with any group hub, nil included:** it ignores the argument and calls `run` with a fresh copy. Correct.
- **`newCommandRowFixture` without the cleanup:**
  - `wireForHub` first writes the board commands as nil, then the fixture writes the markers.
  - Each caller now owns its hub, so leaving the commands unemptied cannot reach another step.
  - `stepStartCost_…` overwrites `open_window_command` on its own copy.

  Correct.
- **Steps that now call `seedBoardTask` after the pair exists:**
  - `stepSeedChild_WriteSeedRewrapsARealDisagreeingChildSeed` and `stepCreateRow_IsIdempotentAgainstAnAlreadyPresentWorktree`: the upsert runs on the copy's board for `task1`, and the wiring follows it as before.
  - `ReadChildRecipe` on a fresh copy still expects "" in the rewrap step.

  Correct.
- **`stepNonPrimeRefusal`, `stepPairDirNamesTheTaskWorktree` (it calls `ReanchorPair` on the copy's `task1`) and the teardown and remove steps:** each runs on its own copy, so removing or re-anchoring `task1` reaches no other step. Correct.
- **`TestArmAt_StartGuardRefusesBeforeAnyWrite` on `beamOnlyHub`:** the beam "b" exists before README is read, the same order as the old "add first" comment. The refusal and `assertNoRunWritten` use "b" consistently. Correct.
- **`TestArmAt_ActRuleSetsAParkAsideOnlyUnderResumeParked` with slug `task1`:** no assertion names the old "parked-task" (`startguard_integration_test.go:200-223`). Correct.
- **beamcli `beamRunHub` build, then the `ownerarchive` rows:** `seedBattenRun` only writes files (`dobbypairanchor_test.go:54-68`), so running it after "v" now exists changes nothing. Each of the two rows takes its own copy. Correct.
- **beamcli `dobbytrace` with `task1` added before "b":** its assertions name `task1`'s refusal and the prime's notices only; none depends on the order the pairs were added (`dobbytrace_integration_test.go:36-120`). Correct.
- **beamcli `dobbyrunwatch` with slug "task" changed to "task1":** the slug is used only through `pairLocation`. Correct.
- **boardengine `publishReconcilePairs(tb, h)` with no pairs (`newReconcileHub(t)`):** it pushes the prime records, and the loop is empty. With pairs ("task", "finished") they are added in order. Correct.
- **boardengine absent-pair rows ("owned"/"stale" became "task"/"finished"; "active"/"done" became "task"/"finished"):**
  - The mapping is one to one.
  - The board entries and the worktree removals use the same new slugs.
  - Each parent subtest takes its own copy.

  Correct.
- **boardengine `pushedPairHub` build:**
  - A `ResolveWorktree` or `PushPairAnchored` failure calls `tb.Fatalf`.
  - A Bolt replayer is consulted only on a rejected Bolt push (`fabricengine/boltreplay.go:89-108`).
  - The first push of a fresh pair diverges from nothing, so the template's state does not depend on whether `InstallReplay` ran first.

  Correct.
- **boardengine `pushedPairOf`:** it reads only the paths, branches and location the push needs. The old priming push now happens in the build, so callers start with both branches on origin as before. Correct.
- **boardengine `AnEndedEntryWritesNoRecord` rows, now on per-row copies:**
  - Each `endingHub` starts with an empty `ended` list, where row 2 used to inherit `endedpair0`.
  - Origin's board then holds only this row's slug, which is the behaviour the row names.
  - Row 2 (`duringBackoff`) ends the slug in the backoff, as before.

  Correct.
- **boardengine `PairPushesAgainstOriginsBoard`, now on per-scenario copies:** the subtests stay sequential, and each copies and ends `pushedpair` on its own hub. The landing scenario's `WriteBoard` reaches its own copy only. Correct.
- **boardengine prime-records rejected-push row on `reconcileTaskHub`:**
  - The prime records upstream is set by the build, where the test used to set it.
  - "task" is published, where "neve" was pushed without an upstream setting; the row reads only prime-records state, the origin tip and the tags.
  - `h.end` commits on the board's branch.

  Correct.
- **fabriccli `newAnchorCLIBeamHub` with the beam made before `sub/.keep`, then `requireAnchorWaitsForViewAction(owner=beam)`:**
  - The view action is registered under the beam's owner in the hub's RunProcDir.
  - The verb moves the prime, so the beam's worktree content never comes into it.
  - The wait and the envelope check are unchanged.

  Correct.
- **fabriccli `trackSubOnPrime`:** the sink-reset cleanup and the commit run as before, and a push failure calls `t.Fatalf`. Correct.
- **fabriccli `TestCommand_PullHub`:** `CloneSecond` runs on the `beamHub` copy, the same order as before. Correct.

**Findings:** none.

Outside my lens, for the handler: several beamcli tests (create, the three changed `deps` tests, land, rootdrive, status, and `landingHub` in `dobbydeps_integration_test.go`) call `CopyRegistered` after `boardkit.InstallReplay(t)`. The boardengine `TestPush_BoardReplay` copies its templates after `InstallReplay` too. That is a PATTERN-test-isolation question ("takes its copies before installing it"), not a correctness one: the results come out the same.

No throwaway repositories were created.

Tool calls:
1. `pushreplay_integration_test.go` 30-66 and 100-225, plus a grep of startguard for slugs: I needed the `endingHub`/`end` bodies, the full prime-records row, and the park test's slug strings, which my context lacked.
2. A grep of fabricengine for `RegisterBoltReplayer` and its registry, to find where replayers are consulted for the `pushedPairHub` build.
3. `fabricengine/boltreplay.go` 40-90 and the `registeredReplayers` users, to see when a replay changes a push's result.
4. `dobbytrace_integration_test.go` assertions, the `ownerarchive` row table, and the `seedBattenRun` body, to check that the order and timing changes are harmless.
