```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: I traced each function and branch the diff adds or changes with one concrete input. I found no correctness defects.

**Functions and branches, the case run, and the result**

- **`scankit.callSites`:**
  - A file with no builder import counts 0. Correct.
  - An aliased import counts the alias only. Correct.
  - A selector reference that is not a call counts 0. Correct.
  - A loop over one call site counts 1. Correct.
  - `HermeticGitEnv`, found through `slices.Contains(exempt, …)`, is left out. Correct.
  - A parse error returns `(0, err)` to the caller. Correct.
- **`scankit.RequireFixtureBuilderCap`:**
  - A parse failure is reported through `t.Errorf` and the walk goes on. The test fails, so nothing is swallowed. Correct.
  - A total at the limit returns. Correct.
  - A total over the limit gives a message identical to the old fabricengine text, with `dir` = "internal/fabricengine" and the advice moved to the end. Correct.
  - With zero files or zero calls, `RequireFloor` fails. Correct.
- **`TestEngineTests_StayWithinTheBuilderCallCap`** (fabricengine), with cap 64: same path as the old inline code. Correct.
- **`TestLoomcliTests_StayWithinTheBuilderCallCap`**, with cap 325: the grep count of call sites outside comments is 325. Correct.
- **`awaitHub.landDependency`:**
  - First call: it commits `landed-1.txt` and marks the dependency done. Correct.
  - Second call: it commits `landed-2.txt` and leaves the board alone. No duplicate-content commit, no second `land`. Correct.
- **`awaitHub.resumeParkedPass`, at Dependency-Await after step 1 of the shared hub:**
  - `commitParkedRecord` resets the record, and the verdict is wait-parked.
  - The merge fast-forwards to `landed-2`, because the task branch holds no commit of its own.
  - The record ends unparked, with merged tip `landed-2` and settled false. Correct.
- **`StuckOnARefusedMerge` step** (third landing, on top of `landed-2`):
  - The dirt file makes the row Stuck and leaves the head unchanged.
  - Once the dirt is removed, the row fast-forwards to `landed-3`. Correct.
- **`awaitRunOverOwnCopy`:** each subtest gets a fresh hub through `newAwaitHub(sub)`, whose dependency is still pending. Correct.
- **`awaitParkedGotoCases`:** `parent := a.t` is the step's subtest, because `steps` set it. The defer restores it after each case. Correct.
- **`TestAwait_ParkedRunGoto…` step 1:** `returnCodeBranchesTo(forkPoint)` resets the task and prime worktrees, which takes the own commit away before the next steps. Correct.
- **`awaitRecaptureSteps`, under the parent test:** it runs over its own hub. If an earlier step fails, `steps` stops the parent with `FailNow`. Correct.
- **`resetDiscussionState`:**
  - An entry holding a running or done status: `SetStatus(nil)`, then `RemoveTask`. Correct.
  - A plain file planted where the discussion directory belongs: `RemoveAll(record.dir)` removes it. Correct.
  - An entry another entry depends on: `RemoveTask` does not refuse a dependent's target (`boardengine/board.go` around line 409). Correct.
- **`recordsFinishedRunEntrySteps`, the row after `DependedOn`:** the reset removes the slug, then the `-after` entry is removed, so the next row starts clean. Correct.
- **`recordsRaddleRunFilingSteps`:**
  - Each row rewrites the board.
  - The store directory is removed by `t.Cleanup` once its row ends.
  - The broken-board row runs last. Correct.
- **`recordsCarryOverStep`, after the goto step left an undecodable plan-ahead file:**
  - The status check is `Contains`-based, so the extra dirt does not break it.
  - The HEAD check is the commit alone. Correct.
- **`readsAheadCheckStep`:** the caller entry holds `running · Plan-Write` from the peers step. Its status is cleared before the upsert, then its run status is set again. Correct.
- **`readsPeersStep`, with the landing step's `task.txt` on the caller:** `parentCommits` still lists only the two prime commits. The board still holds 4 tasks. Correct.
- **`readsGatherRunsStep`:**
  - `boardkit.WriteBoard` replaces the board.
  - The status of `nostatus` is absent.
  - The origin record of `noorigin` is removed.
  - The result is `[running, paused]`. Correct.
- **`TestWiring_DarnTreeScopeClassifiesAtEachCall`, with pairs forked at the template base and `x.go` on the prime first:**
  - The rename diff is still `internal/x.go` → `tools/x.go`.
  - The chain is built on the prime HEAD, which now holds `p.go` and `q.go` too. The leader's detached diff is still `docs/one.md` plus `tools/two.go`.
  - The scoped pair's merge steps are unchanged.
  - Correct.
- **`DetachedPairsReadTheTaskBranch`:** the copy is detached once. The no-marker row runs, then the marker row writes the marker. Both read the original branch. Correct.
- **`wiringRunOwnerVerdict`:** one copy per row. `boardkit.InstallReplay` sets no environment variable, as before. Correct.
- **`TestPusher_SeamsOverAHubWithOnePair`:**
  - The rescue step pushes code rescue branches.
  - The push-now step then commits to records and asserts the commit is unpushed and the push-now mark is on the ledger entry.
  - The rescue entries do not interfere. Correct.
- **`wiringBeamRegistration`:** `AddPair(&fromBeam)` calls `Topology.Add(beamLocation, …)`, as the old direct `Topology.Add` call did (`hubforge/hub.go:501`). Correct.
- **`verbsStubProviderRegistration` with `${env:LYM_SHUTTLE_CLAUDE:-}`:**
  - The bootstrap test sets it with `t.Setenv`, and that test never calls `t.Parallel`.
  - The strand test passes it only to its subprocess environment.
  - It is the claude engine's own shipped key (`claudeengine/template.yaml:1`). Correct.
- **`historyDriftStep`, then `historySubjectsStep` on one copy:** the drift step commits only on the records side. The code-subject baseline is read after it. Correct.

**Findings**

None.

Outside my lens: `forgeRaddleRun` (`readsfamily_pairhub_test.go:191`) has no caller left, and its `hubforge.CopyHub` call is counted inside the 325 cap.

Tool calls:
1. Grepped `boardengine.RemoveTask` and read `awaitHub.returnCodeBranchesTo`. My context lacked RemoveTask's dependent-refusal behaviour and the body of the branch reset helper.

No throwaway repositories created.
