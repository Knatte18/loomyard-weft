# Run the PR-review verb against real GitHub when a landing reaches it

The PR-review verb's tests hand-write GitHub's answers, so a change in how GitHub answers goes unnoticed.
This adds `TestReview_RealGitHub` in `internal/prreview`, which runs `prreview.Review` end to end against a real pull request.
A recording would go stale as silently as a hand-written answer, so the test reads GitHub live.
It is a `tier4` (network) test, and a new `gate.tiers.<tier>.diff_only` setting lets a `--gate` call run such a tier only over the packages the diff reaches.
Once the hub's `gate.yaml` sets `diff_only` on `tier4` and lists `tier4` on the `finalize` key, `Finalize` runs the test for a landing whose change reaches `internal/prreview`.
A change on GitHub's side then shows at the next landing that reaches the verb.

## What changes

- `internal/prreview/review_realgithub_test.go` pins `Knatte18/lym-test` pull request #2 (branch `dummy-r2-greet`) as constants.
  It points a copied hub's origin at that repository, runs `Review`, and checks the pair's branch, its `HEAD` against GitHub's tip, its upstream,
  the review-pair record and the opened agent, then removes the pair and checks the worktree is gone.
  When the branch is missing, or the pull request is closed or merged, the test fails with a message naming the repository, the branch and the pull request.
- A new per-tier setting, `gate.tiers.<tier>.diff_only` (`gateslot.Tier.DiffOnly`).
  Under the `go` scoper, a `--gate` key of scope `all` runs such a tier over the impacted set of the diff from the merge base with the parent branch, instead of the whole tree.
  `narrowDiffOnlyTiers` in `internal/gatecli/scope.go` does the narrowing and records scope form `base`, with a guard step for the guard tests the narrowed share leaves out.
  The tier runs whole, with the reason printed, when the worktree has no parent branch, the merge base is unreadable, or the set falls back to whole.
  It also runs whole under `--no-carry` and when its command takes no targets.
  `diff_only` beside `carry: false` is refused at config load (`decodeTier` in `internal/gateslot/tiers.go`).
- A guard run, which times only the tests it names, no longer gives the budget notice that an exemption can go (`checkBudget`).
- The guard-marker scan already refused a marker in a test file of any tier above `tier1`.
  Its refusal message and the docs said `tier2` and `tier3`, and now say "above `tier1`".
- `docs/benchmarks/running-tests.md` and `pattern/PATTERN-test-speed.md` describe five tiers and `tier4`.
- Tests cover the setting:
  a `TestGateTest_Scopes` row in `internal/gatecli/scopes_integration_test.go` seeds a `tier1` guard test and asserts its guard run,
  both on a plain `--gate finalize` call and under `--tier0-base`;
  a `TestLoadConfig` row covers the `diff_only` beside `carry: false` refusal.

## Design decisions

- The read runs unauthenticated when neither `GH_TOKEN` nor `GITHUB_TOKEN` is set, so no token goes into config.
  With one set, the test uses `prreview.OriginHeads`, the reader `Review` gets in production.
  `export_test.go` exposes `GitHubHeads` for the unauthenticated path.
- The change creates no repository and writes no hub config.
  `lym-test` already holds a same-repo open pull request; when it is gone the test fails naming it, and a dedicated repository is then a separate decision.
- `tier3` stays out: it holds the LLM tests and runs by hand.

## To check by hand

- `TestReview_RealGitHub` was run against real GitHub, unauthenticated, with `lym gate test --tier 4 ./internal/prreview -- -run TestReview_RealGitHub`: it passed in 2.8s.
- The hub's `gate.yaml` is not changed here.
  The hub already declares `tier4` (`LYM_TEST_TIER: "4"`, `manual: true`, `farm: false`) with no `diff_only`, on no gate key, and `finalize` lists tiers 0, 1 and 2.
  What is left is `gate.tiers.tier4.diff_only: true` and adding 4 to `gate.gates.finalize.tiers`.
  A hub without the tier would also need its command and `env`.
- `TestReview_RealGitHub` drives `Review` with a stand-in `OpenAgent` that only records the request.
  Check that this stand-in is acceptable for a test meant to meet the real service, as it covers GitHub's answers but not the agent launch.

## Merge danger

**Door:** two-way
**Blast radius:** gate
