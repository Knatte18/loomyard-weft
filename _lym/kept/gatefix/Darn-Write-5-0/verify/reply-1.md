All failures in the report are fixed.
`lym gate test --gate darn-write` passed on the tree that was then committed (0 failed), and `lym loom lint-comments --base 68282835a` is clean.
The gate reports two tests skipped for a missing program (`cargo` is not on PATH for one of them), so it does not carry this pass.

- `TestCLIForm_EveryCommand`: `lym board upsert` help was over the cap, so the `origin_branch`/`review_pull_request` line moved to the `boardcli` package doc.
  The `lym review` usage token is now `<branch-or-pull-request-number>`.
- `TestWire_EverySeamFilled` (loomcli, battencli) and the three `envkit` tests: `Sampler.SubjectGone` is listed as nil-legal, as the sampler session accepts it unset.
  The commit carries a `Loosened-Check` trailer.
- `TestAdd_WiresAPairAndRollsBackAFailedOne/MakesThePairOverANamedOriginBranch` and `TestRemovalsOfAReviewPair`: the fixtures referenced a records branch the bare origin does not hold.
  They now push it from the prime's records worktree. No assertion changed.
- `TestOverview_RealFilePassesCheck`: `PATTERN-pair-remote` is shortened to fit the cap ("host outages awaited" to "outages awaited", "never a review pair" to "no review pair"). The rule is unchanged.
