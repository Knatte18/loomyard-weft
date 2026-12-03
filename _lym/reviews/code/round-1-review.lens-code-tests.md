```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens review of the diff's tests.

**Per critical behaviour, the test that pins it**

1. **A `diff_only` tier of a key of scope `all` runs over the impacted set of the diff from the merge base, not the whole tree.** A break here sends the wrong targets, or none, to a landing's tier. Pinned by `TestGateTest_Scopes` / "a diff_only tier of a key of scope all runs over the diff from the merge base and the key's other tiers whole". `wantArgs` expects tier1 `./lib ./user` and `wantDerivation` expects the merge base for tier1 (`internal/gatecli/scopes_integration_test.go:158-159`).
2. **The key's other tiers keep their own scope beside the narrowed `diff_only` tier.** This covers tier0 whole, and tier0 narrowed with its guard step under `--tier0-base`. Pinned by the same row (`scopes_integration_test.go:158` and `:162-164`, `guardInvocation`).
3. **`gate.tiers.<tier>.diff_only` is decoded from `gate.yaml`.** Pinned by the same row, which writes the key into the hub's config file and drives the real gate (`scopes_integration_test.go:147-155`).
4. **A narrowed `diff_only` pass is never recorded as whole-green.** If it were, a later call could carry it over as a whole run, which would land untested code. Already guarded by existing logic and not changed by the diff. `recordPass` decides `Whole` from each invocation's own targets against `all_targets`, not from `sc.whole` (`internal/gatecli/green.go:580`). A narrowed invocation is recorded by its packages. No new test is needed.
5. **The PR read (`githubHeads.Head`/`headOf`) and the pair checkout on the head branch match what real GitHub serves.** Pinned by `TestReview_RealGitHub` (`internal/prreview/review_realgithub_test.go:96-111`). It checks the pair's HEAD against `ls-remote`, the upstream, and the URL GitHub serves.
6. **An inert-only diff gives an empty share for a `diff_only` tier.** No test covers this. It is not critical: a break runs more or fewer tier4 tests on an inert-only change, which lands no wrong code. No finding.
7. **The fallbacks to whole** (no parent branch, unreadable merge base, a set that falls back) have no test. They are not critical, since a break runs more than needed. No finding.

**Findings**

- **LOW, design.** Location: `internal/prreview/review_realgithub_test.go:123-128`.
  - Summary: the real-GitHub test re-asserts that removing the review pair leaves no worktree. That behaviour involves no GitHub answer, and the tier1 test already covers it.
  - Covering test: `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent`, whose doc says "Removing the first pair pushes nothing to origin's records store" (`internal/prreview/review_test.go:33`).
  - Fix: keep the `RemoveReviewPair` call as cleanup if needed, and drop the `os.Stat` assertion, `t.Errorf("pair %s stands after its removal ...")`. Drop the "Removing the pair then leaves no worktree" line from the doc comment too.

No narrow tests were added that one broad test could hold: the gatecli case is a row in the broad `TestGateTest_Scopes`.

Tool calls:
1. Read the `scopesConfigWith`, `wantArgs` and `wantDerivation` helpers in `scopes_integration_test.go`, to know what the new row asserts. Also grepped the gateslot tests for tier-key decode coverage. My context held neither.
2. Grepped `green.go` for how a pass is recorded whole. My context did not hold the green-record consumer.
3. Read `internal/gatecli/green.go:540-600` (`recordPass`), to settle whether a narrowed `diff_only` run could be recorded as whole-green.

I created no throwaway repositories.
