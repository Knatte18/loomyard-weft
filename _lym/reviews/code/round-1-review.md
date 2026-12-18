---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/wiringfamily_pairbudget_test.go#wiringHardenerRecipe
    summary: The diff drops the hardener wiring's tree-scope assertion. That assertion was the only test of recipeTrees' hardener branch, which reads hardener.yaml whatever darn.yaml says. No loomcore, landingshed or runpusher row holds the rule, and no Loosened-Check trailer names the removal.
    fix: "In wiringHardenerRecipe (internal/loomcli/wiringfamily_pairbudget_test.go), after the Env.DarnVerifyAttempts check, commit a file under tools/ on the template pair. Use a name of its own, such as `gitkit.CommitFile(t, hub.PairCodeWorktree(slug), \"tools/h.go\", \"package tools\\n\", \"tools change\")`, because the later DarnTreeScopeFollowsTheTaskDiff step commits tools/a.go on the same copy. Then assert `c.env.VerifyTreeScope(\"harden-burler-fix\")` returns `\"lym gate test --wait --gate harden-burler-fix ./tools/...\"`, true and nil. The step seeds darn.yaml with the template's empty tree_scope and hardener.yaml with `tree_scope: {\"docs\": \"\", \"tools\": \"./tools/...\"}`, so a scoped answer can come only from hardener.yaml. Unverified: that the restored assertion fails when recipeTrees' hardener branch reads darn.yaml (not run), and that the extra tools/ file leaves the later risk-budget and tree-scope steps' expectations as they are (those steps rank core/ and read ./tools/..., which the file does not change, but I did not run them)."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_ARunLandsAlone
    summary: D3 keeps four queue flows and says every other subtest of the four tests goes. The diff keeps two more subtests, AFailedEntryRemovalKeepsDone in the lone-run flow and ACulpritLeaderLandsNothingAndGoesToItsFixer in the bisect flow. The change description gives this as the writer's own design decision, and no ruling covers it.
    fix: "Leave both kept phases in place, AFailedEntryRemovalKeepsDone in finalize_queue_integration_test.go and ACulpritLeaderLandsNothingAndGoesToItsFixer in finalize_queue_bisect_test.go, and defer this finding to the run's parent. The parent chooses one of two things: rule the two kept steps in, since the change description says no table row can drive either case; or have them dropped, together with the change description's two design-decision bullets about them."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/pawlwiring.go:212
    summary: The diff moves every hand-built local-branch ref in landingdeps.go onto loomcore.LocalBranchRef, but pawlwiring.go still joins the refs/heads/ prefix and origin.ParentBranch by hand at its HeadHoldsCommitsNotIn call.
    fix: "In internal/loomcli/pawlwiring.go:212, replace `beam.HeadHoldsCommitsNotIn(\"refs/heads/\" + origin.ParentBranch)` with `beam.HeadHoldsCommitsNotIn(loomcore.LocalBranchRef(origin.ParentBranch))`. pawlwiring.go already imports internal/loomcore, and LocalBranchRef is exported from internal/loomcore/landingreads.go."
---

### [MEDIUM] The hardener tree-scope check is dropped with nothing holding it

**Location:** `internal/loomcli/wiringfamily_pairbudget_test.go#wiringHardenerRecipe`

**Issue:** At the review base, `wiringHardenerRecipe` committed `tools/a.go` and asserted `c.env.VerifyTreeScope("harden-burler-fix")` twice: once over hardener.yaml's trees, and again after darn.yaml's `tree_scope` changed. The diff removes both assertions (diff piece 011, lines 315-325). The step still seeds `tree_scope` in hardener.yaml (`wiringfamily_pairbudget_test.go:105`) but no longer reads it.

The rule behind the check is `recipeTrees` (`internal/loomcli/hardenwiring.go:440-459`), which picks hardener.yaml for a recipe with the harden-fix engine and darn.yaml otherwise. That rule is not among those D5 moved, and no core row holds it. A search of the repository's tests finds no other test of the `harden-burler-fix` tree scope: `internal/shedrecipe/entries_harden_integration_test.go:27` fakes `VerifyTreeScope` outright.

So the removal is a loosened check with no `Loosened-Check:` trailer and nothing else covering it. D5 allows dropping a step only when a core row now decides its rule. The new tree-scope step (`wiringfamily_treescope_test.go`) reads darn.yaml alone.

### [MEDIUM] Two queue subtests kept beyond D3's four flows

**Location:** `internal/loomcli/finalize_queue_integration_test.go#TestFinalizeQueue_ARunLandsAlone`

**Issue:** D3 says the queue family keeps four flows, and that "Every other subtest of `TestFinalizeQueue_ARunLandsAlone`, `TestFinalizeQueue_ABatchLandsItsRuns`, `TestFinalizeQueue_AFailedBatchBisects` and `TestFinalize_IndexRowOverRealParents` goes". The diff keeps `AFailedEntryRemovalKeepsDone` (`finalize_queue_integration_test.go:566`) and `ACulpritLeaderLandsNothingAndGoesToItsFixer` (`finalize_queue_bisect_test.go:84`). The change description (`_lym/landing/summary.md:98-100`) explains both as the writer's own design decision, saying no table row can drive either case. That reason may hold, but keeping steps the amended entry drops is the parent's call, and no ruling makes it.

### [LOW] One hand-built ref name left in the D5 files

**Location:** `internal/loomcli/pawlwiring.go:212`

**Issue:** The diff adds `loomcore.LocalBranchRef` and uses it at every `refs/heads/` site in `landingdeps.go`, including the other `HeadHoldsCommitsNotIn` call in `pullRequestDepsGuardedBy`. `pawlwiring.go:212` keeps the literal, so one of the four D5 files still names the ref by hand beside the helper that owns it.

## Rejected

- The scope lens's F-3 (NIT): the cleanup waits on a bare `<-poll.C` receive instead of "a timer inside a select". The decision's aim is a wait the sleep sampler does not count, and a receive on a ticker's channel is that same timer wait; a select with one case would add nothing. This is not a defect.
- My own check of `runpusher.SettleRefused`, whose direct test callers the deleted parent push tests were: `TestRun`'s row `AGuardRescueStillSettlesALandingOriginHolds` still reaches it through `settleBesideRescue` (`internal/runpusher/run.go:836`), so its coverage is not lost.
- My own check of the dropped `friction note and drive report` row of `TestStatusCommitPathspec`: the `friction note` and `drive report` rows (`wiring_commitstatus_test.go:338-358`) still hold both halves.
- The other dropped steps I spot-checked are held elsewhere, as the scope lens also found:
  - the leading-dot tree-scope refusal (`wiring_darn_test.go:500`);
  - the ahead-of-upstream stop (`landingshed/finalize_test.go:1237`, `finalize_unlocked_test.go:197`);
  - the circling slug refusals (`review_test.go:78-86`);
  - the drift verdict (`landingshed/describe_test.go`).
