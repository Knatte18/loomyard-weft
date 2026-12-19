# Card 11 — fabriccore-host-git-rules

**Create:**
- `internal/fabriccore/hostgit.go`
- `plan:internal/fabriccore#HostCommitRefusal` -> `func HostCommitRefusal(treeUnchanged, allowEmpty bool) string`
- `plan:internal/fabriccore#HostResetMoves` -> `func HostResetMoves(target, ownTip, headCommit string) bool`
- `plan:internal/fabriccore#HostGitFloorFacts` -> `type HostGitFloorFacts struct`
- `plan:internal/fabriccore#HostGitFloorSource` -> `func HostGitFloorSource(f HostGitFloorFacts) string`
- `plan:internal/fabriccore#HostOwnBranchRefusal` -> `func HostOwnBranchRefusal(prime bool, ownBranchErr string) (string, bool)`
- `plan:internal/fabriccore#HostRecordsBranchRefusal` -> `func HostRecordsBranchRefusal(branch string, found bool) string`
- `plan:internal/fabriccore#HostRecordsCommitSkips` -> `func HostRecordsCommitSkips(treeUnchanged, allowEmpty bool) bool`
- `plan:internal/fabriccore#HostRecordsPullFacts` -> `type HostRecordsPullFacts struct`
- `plan:internal/fabriccore#HostPullStep` -> `type HostPullStep int`
- `plan:internal/fabriccore#HostRecordsPull` -> `func HostRecordsPull(f HostRecordsPullFacts) (HostPullStep, string)`
- `plan:internal/fabriccore#HostBoltHeadRefusal` -> `func HostBoltHeadRefusal(checkout, headRef, headCommit string) string`
- `plan:internal/fabriccore#HostRouteFacts` -> `type HostRouteFacts struct`
- `plan:internal/fabriccore#HostRoutes` -> `func HostRoutes(f HostRouteFacts) bool`
- `plan:internal/fabriccore_test#TestHostGitChoices` -> `func TestHostGitChoices(t *testing.T)`

**Edit:**
- `internal/fabricengine#runHostCommit`
- `internal/fabricengine#runHostReset`
- `internal/fabricengine#hostGitFloor`
- `internal/fabricengine#readOwnBranch`
- `internal/fabricengine#ReadHostRecordsFacts`
- `internal/fabricengine#runHostRecordsCommit`
- `internal/fabricengine#runHostRecordsPull`
- `internal/fabricengine#ReadHostBoltFacts`
- `internal/fabricengine#ownRecordsRoute`
- `internal/fabricengine#tentOwnPair`
- `internal/fabricengine#tentBoardRoute`
- `internal/fabricengine#commitBoardPaths`
- `internal/fabricengine#commitRecordsPathsHeld`
- `internal/fabriccore_test#TestHostRunRules`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `10-fabriccore-destroy-ownership`

**Intent:**
Move the host-git rules `internal/fabricengine` still decides inline into `internal/fabriccore` (D3), as `PATTERN-fabric-core` requires; the engine reads the facts and acts on the answer.
The broker's admission rules in `internal/strandbroker/decidegit.go` are another package's and stay.

- `hostgitrequest.go`: `HostCommitRefusal` holds the empty-commit refusal ("nothing to commit; way forward: stage a change first, or pass --allow-empty");
  `HostResetMoves` the reset choice (moving unless the target is the own tip or the head);
  `HostGitFloorSource` the git floor's source (the origin tracking tip, else the merge base of the own tip with the first parent ref found, local or origin, else none);
  `HostOwnBranchRefusal` the own-branch refusal (the prime worktree is a hard error, a pair-own-branch error becomes the refusal text).
  `fabriccore#ResetFloorRefusal` and `HostResetRefusal` already hold the floor's and reset's refusals and stay.
- `hostrecords.go`: `HostRecordsBranchRefusal` the missing records branch refusal; `HostRecordsCommitSkips` the empty-commit skip;
  `HostRecordsPull` the pull choices (no upstream and a missing upstream ref refuse, an equal or ancestor upstream is a no-op, a non-fast-forward refuses as diverged, otherwise fast-forward), each refusal in its words,
  its answer a `HostPullStep` (refuse, nothing, fast-forward) beside the refusal text.
- `hostbolt.go`: `HostBoltHeadRefusal` the refusal of a Bolt HEAD with no branch.
- `commitweftpaths.go` and `tentrecords.go`: `HostRoutes` holds whether a write goes to the host (inside a tent, with the worktree set, and the path the own pair's records worktree or the Bolt directory);
  whether routes are installed is no fact of it.
  When `HostRoutes` answers true, the engine still calls `installedRoutes`, which refuses with its words ("this process installed no routes to the host … way forward: run the verb through the lym binary") when none are installed, as `ownRecordsRoute` and `tentBoardRoute` do today;
  so a tented write with no routes refuses and never falls back to the local `StageAndCommit`.
  `commitRecordsPathsHeld` and `commitBoardPaths` take the host route or the local `StageAndCommit` by the answer.
  `commitRecordsPaths` keeps its skipped-git and empty-path returns ahead of `commitRecordsPathsHeld`,
  and `commitBoardPaths` keeps its order: the local `StageAndCommit` when no host route applies, and the empty-paths return only on the host route.

Tests, tier0 in package `fabriccore_test`, literal expected values:
the refusal texts (`HostCommitRefusal`, `HostOwnBranchRefusal`, `HostRecordsBranchRefusal`, `HostBoltHeadRefusal` and `HostRecordsPull`'s refusal text) join `internal/fabriccore_test#TestHostRunRules` as rows of its `{name, got, want}` table, the wanted substrings naming the refusal and its way forward;
the answers that are no refusal (`HostResetMoves`, `HostRecordsCommitSkips`, `HostRecordsPull`'s step, `HostGitFloorSource` and `HostRoutes`) are rows of `TestHostGitChoices` (new, in `hostrun_test.go`), one `{name, got, want any}` table compared with `reflect.DeepEqual`,
since `TestHostRunRules`' substring rows cannot fail on a wrong bool, step or ref and no table of the package holds these answers.
When the new test takes `internal/fabriccore`'s count past its merge-base count, run `lym gate baseline raise github.com/Knatte18/loomyard/internal/fabriccore --reason <why>` naming it, and add the line to `docs/benchmarks/test-cut-landing-fabric.md` (D8).
`TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` and `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` keep reaching the requests end to end; no engine flow is cut (D1).
The rows add under 0.05 seconds to one tier0 run.

**ImpactSummary:** Thirteen host-git and routing functions in fabricengine take their choice from fabriccore with unchanged signatures and words; strandbroker and every caller stay as they are.

**Commit:** 11: Move the host git, records, Bolt and routing rules into fabriccore
