# A tier4 test reviews a real GitHub PR where a landing reaches it

The PR-review verb's tests hand-write GitHub's answers, so a change in how GitHub answers goes unnoticed.
A replayed recording would go stale just as silently.
This change adds a test that runs the verb against real GitHub instead,
and a gate tier setting that keeps the test off every landing except those whose change reaches it.

## What changes

- **`gate.tiers.<tier>.diff_only`** (`internal/gateslot`, `internal/gatecli`).
  A `--gate` call of a key of scope `all` normally runs a `diff_only` tier over the whole tree.
  With this setting it runs that tier, under the `go` scoper, over the impacted set of the diff from the merge base with the parent branch.
  The other tiers of the call keep their own scope, including tier0's narrowing under `--tier0-base`.
  An inert-only diff runs nothing for the tier.
  The tier runs whole when the worktree names no parent branch, the merge base cannot be read or the set falls back to whole,
  and stderr names the reason.
  A call without `--gate` is not affected.
- **`TestReview_RealGitHub`** (`internal/prreview`, `tiergate.Require(t, 4)`).
  It builds a hub whose code origin is `https://github.com/Knatte18/lym-test.git`
  and reviews that repository's open pull request #2, from branch `dummy-r2-greet`.
  The repository, number and branch are named constants.
  It checks four things:
  the pair stands on the head branch at the tip GitHub serves (`git ls-remote`), with `origin/dummy-r2-greet` as upstream;
  the review-pair record names the pull request and its URL;
  the agent open is asked for `pr-2-review` in the pair;
  and removing the pair leaves no worktree.
  The agent open is the test's own function, since a real open starts an LLM session.
  The test reads GitHub through `OriginHeads` when `GH_TOKEN` or `GITHUB_TOKEN` is set.
  Otherwise it reads the public repository unauthenticated, so no token has to go into config.
  It allows the https transport in the hub's code repository, which the hermetic git environment otherwise refuses.
- The hand-written GitHub answers stay in the lower tiers' tests.
- `pattern/PATTERN-test-speed.md` names `tier4` and how a landing runs it.

## Design decisions

- **Network tier, not tier3.**
  tier3 holds the LLM and desktop tests and runs only by hand.
  The new test needs no LLM, so it gets a tier of its own that a landing gate can list.
- **A tier setting, not a second gate call.**
  `diff_only` reuses the per-tier share a scope already carries, so Finalize's call and its fixer handling stay one call.
- **The test repository.**
  `Knatte18/lym-test` already holds an open pull request from a branch of its own repository, so no repository is created.
  When that pull request closes, the test fails and names it; a dedicated repository is the follow-up then.
- **Hub config after landing.**
  tier4 is declared on the hub (`manual`, `farm: false`, listed on no key).
  Once this lands, the hub sets `tiers.tier4.diff_only: true` and adds tier 4 to `gate.gates.finalize`'s tiers.
  The change ships no config write.

## Verification

- `lym gate test --tier 4 ./internal/prreview -- -run TestReview_RealGitHub` passed against GitHub (1 test, 2.8s), reading unauthenticated.
- `TestGateTest_Scopes` gains the row "a diff_only tier of a key of scope all runs over the diff from the merge base and the key's other tiers whole".
  It covers a plain `--gate finalize` call and one under `--tier0-base`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
