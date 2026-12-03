```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions** (the goal points under `## Goal` plus the record's added entry):
- D-a: a test repository on GitHub holds a PR the test checks out and opens a review on. The added entry amends this: pin Knatte18/lym-test PR #2 and create no repository.
- D-b: one test in a network tier of its own, not tier3, runs the PR-review verb's checkout and review path end to end.
- D-c: `Finalize` runs the network tier scoped to the landing's touched packages, so the test runs only when the verb's code changed.
- D-d: the hand-written answers stay for the fast tiers.
- A1 (added entry, parent, 2026-12-03):
  - the repo, PR number and branch are named constants, and the run creates no repository;
  - the test fails naming the PR when the PR is gone;
  - the run ships no hub config write or reconcile;
  - the read runs unauthenticated when neither `GH_TOKEN` nor `GITHUB_TOKEN` is set.

**Changes → decision**
- C1, `gate.tiers.<tier>.diff_only` as a tier setting (`internal/gateslot/tiers.go`, `template.yaml`, `doc.go`): traces to D-c, the mechanism that keeps the tier to the landing's change.
- C2, `narrowDiffOnlyTiers` and its wiring (`internal/gatecli/scope.go`, `keynames.go`, `doc.go`): traces to D-c.
- C3, the new row in `TestGateTest_Scopes` (`internal/gatecli/scopes_integration_test.go`): forced by C2, since it is C2's test.
- C4, `TestReview_RealGitHub` plus the `GitHubHeads` export (`internal/prreview/review_realgithub_test.go`, `export_test.go`): traces to D-b and A1. The named constants are at review_realgithub_test.go:49-57. The unauthenticated path is at :64-66. When the branch is gone the test fails naming the PR (:87-89); when the PR is closed or merged it fails through Review's error (:97-99). It creates no repository.
- C5, tier4 in `pattern/PATTERN-test-speed.md`: traces to D-b's own tier, and is also the rule document C1, C2 and C4 make stale.
- C6, commit ef512277e (comment re-breaks in `internal/gatecli/doc.go`, `scope.go` and `review_realgithub_test.go`): forced by C2 and C4, since it only rewraps comments those changes added.

**Decision → changes**
- D-a: C4 (the PR as amended by A1).
- D-b: C4, C5.
- D-c: C1, C2, C3. Putting tier4 into `gate.gates.finalize` is left to the orch after landing, as A1 directs.
- D-d: no change needed. `review_test.go` still uses `scriptedHeads` and the diff does not touch it.
- A1: C4. No hub config file is in the diff (the `git show --stat` of all three commits confirms it).

**Findings**
None. Every change traces to a decision or is forced by a traced change, and every decision is built.

I created no throwaway repository.

Tool calls:
1. `git show --stat` of the three commits in the range, to map each commit's files to a purpose; my context held the per-package diff but not the per-commit file split.
