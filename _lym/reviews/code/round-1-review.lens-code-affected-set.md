```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or describes it.

**Per change: the set found, covered or not**

- **`tentGuard.gitWrites` / `primeGitDir` and `tentGuards` probing the code store's dirs and the two roots** (`tenterreach.go`)
  - Callers: `checkSessionStart`, `outsideTentGuards`, then `reviveLine` and `codeRunConfinement`. Covered; `codeRunConfinement` clears `primeGitDir`.
  - Tests: `TestRunner_StartsSessionsInTenter` (wantGuarded updated), `TestTentReach` (rows added) and `TestTentAccount` (`linkedCheckout`). Covered.
  - Docs: the `tentGuards` doc, the `shuttleengine/doc.go` paragraph and the `tenter.go` file header. All updated, but `doc.go`'s statement about the shipped policy is wrong at HEAD (F1).
- **`checkStart`'s new prime refusal and git-write refusal**
  - Callers: launch, revival and code run. All reach it.
  - Assertions on the generic message: `accountlinks_linux_test.go:111` asserts `"lets a start write or redirect "`. That message is unchanged, so covered.
  - Refusal text claims "the approved policy is older than the shipped agent policy, which grants no such write". Wrong at HEAD (F1).
- **`tenting.HostGitConfigRoot`, and `HostGitConfigDir` reworked onto it**
  - Callers of `HostGitConfigDir`: `fabricengine/hostgit.go:111`, `broadhostgit_linux_test.go:58` and `hostrunkit.go:25`.
  - The wrapped error text changed from "host git config directory" to "host git config root"; no test or caller asserts the old text. Covered.
- **`Confinement.OutdatedAgentPolicyWayForward`**
  - Its only caller is `checkStart`; `TestTentReach`'s `outdatedPolicy` texts assert it.
  - It names `internal/tenting/agentpolicy/grants.yaml`, which at HEAD still grants the probed writes (F1).
- **`Check.LandlockMissing`**: only caller is `checkStart`, asserted by the `TestTentReach` noLandlock rows. Covered.
- **`PATTERN.md` lines (declared changes)**
  - `PATTERN-tent-git-writes` added and `PATTERN-strand-broker` changed, each with the declared text word for word. Landed.
- **`pattern/PATTERN-tent-git-writes.md` (new): the tests it cites**
  - Every named test exists: `TestGitShimDirs`, `TestForAgent_FillsTheGitShimDir`, `TestTentAccount`, `TestRealGit_SkipsEveryShimDirectory`, `TestRun_NeverStartsAShimDirectorysGit`, `TestRead` in gitshim, `TestRun_RunsTheHooksAndForwardsOrPasses`, `TestDecide`, `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts`, `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy`, `TestOwnBranchPlumbing`, `TestForHostGit`, `TestAgentPolicy_MatchesTenterLymAgentTestData`, `TestTentReach`, `TestSandboxedRoleGuard`, `TestHostMerge_StepsActOnTheOwnBranchOnly`, `TestResetForTent_MovesOnlyTheOwnBranch`, `TestMergeTree_InsideATentLeavesTheStoreUnchanged` and both smoke tests.
  - "The grants" rule and the lead paragraph are false against `grants.yaml` at HEAD, and the test cited for that rule does not hold it (F1).
- **`pattern/PATTERN-strand-broker.md`**
  - New git-request section: `TestClient_SpeaksTheBrokerVerbs` exists.
  - New lead clause, "never writes the code store's git itself": false against the shipped policy at HEAD (F1).
  - The tent-check bullet points to `PATTERN-tent-git-writes`. Consistent.
- **Related rule docs**
  - `PATTERN-gitrepo-client-boundary` already states the shim exception. No change forced.
  - `PATTERN-tent-exits` and `PATTERN-lym-files` hold no statement about the start check or the grants. Not affected.
- **Commit messages**: the range has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. Commit `814e6fca` matches the code.

**Findings**

- **F1**
  - Severity: BLOCKING. Class: consistency.
  - Location: `pattern/PATTERN-tent-git-writes.md` ("The grants" and the lead paragraph), with the same claim in `pattern/PATTERN-strand-broker.md:3`, `internal/shuttleengine/doc.go` (added lines 33–34) and `checkStart`'s refusal text in `internal/shuttleengine/tenter.go`.
  - Summary: these texts say the shipped agent policy grants no write on the code store's `objects`, `refs` or `logs`. At HEAD it still does (`git-objects`, `git-refs` and `git-logs`, each `[read, write]`). So the declared `PATTERN-tent-git-writes` rule ("the tent holds no write grant on the store's objects, refs or logs") does not hold at HEAD.
  - The refusal's way forward cannot clear itself: it says to copy the shipped policy, which still holds the grants the new probe refuses. In every linked worktree, a tented start under the shipped policy is refused for good.
  - The test cited for "The grants", `TestAgentPolicy_MatchesTenterLymAgentTestData`, only compares against tenter's v0.5.0 test data. No test asserts the absence of those grants, though the entry is marked `(test)`.
  - Evidence:
    - `internal/tenting/agentpolicy/grants.yaml`: the `git-objects`, `git-refs` and `git-logs` grants with `access: [read, write]`, and the header line "every ref and object of both git common dirs".
    - `go.mod:8`: tenter v0.5.0.
    - `tenter.go` `checkStart`: the `gitWritable` refusal text.
    - Diff `004-pattern.diff`: the lines "The shipped agent policy … grants no write" and "Held by `TestAgentPolicy_MatchesTenterLymAgentTestData`".

**Tool calls**

1. Checked that each test the new PATTERN files cite exists. My context held their names but not their definitions.
2. Grepped for callers of `HostGitConfigDir` and `GitShimRoot`, assertions on the refusal message, and docs that mention tented prime starts. These sites were outside the manifest.
3. Read the head of `PATTERN-strand-broker.md` and the tent lines of `PATTERN-gitrepo-client-boundary`, `PATTERN-tent-exits` and `PATTERN-lym-files`. These rule documents were not in my context.
4. Checked whether the real-tenter tests (the smoke tests and `accountlinks_linux_test`) start under the shipped policy. Their setup was not in my context.
5. Read the tenting and policy setup of `smoke_broker_gitshim_test.go`, to see whether the new probes reach it. Not in my context.

I created no throwaway repositories.
