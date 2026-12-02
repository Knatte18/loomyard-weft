---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: deferred
    reason: "Carried and deferred a second round in a row. The fix needs recordings of GET /repos/{owner}/{repo}/pulls/{number} for a closed, a merged and a fork's pull request, which only a tier3 run against real GitHub that creates and closes pull requests produces, an outward act the operator runs and no fixer may run. Hand-writing the recordings would fake their source, which the stand-in rule forbids. What closes it: the operator makes the recordings under internal/testkit/ghrec/testdata, after which a fixer adds HeadsFromClient and moves the tests onto the replay; or the operator rules that the hand-written answers stand until then, which the record takes only before Code-Review has begun."
---

# Fixer-report, round 2

## What changed

F1, in two commits: `3c0b5921f` and `f4c97273c`.

- `internal/pairteardown/leftover.go`: `RemoveReviewPair` removes a review pair the hub's review-pair record names, in local mode (`Local: true`), so no origin step runs and its records branch, named after the pull request's head branch, is never pushed.
  `RemoveOrphanPair` routes a recorded slug there with force and no archive push.
  The uncommitted paths are kept under a snapshot tag only when `force` overrides them, so a refused removal leaves no tag.
- `internal/prcli/cli.go`: the verb `lym pr remove <number>` with `--force`, over `RemoveReviewPair`.
  The number parse and the prime resolution are now shared with `review`.
  The review Long says both removals are local and that `lym fabric remove` would push the records branch.
- `internal/prreview/review.go`: the already-stands refusal names `lym pr remove <number>` in place of `lym fabric remove`.
- `internal/prreview/doc.go`, `internal/pairteardown/doc.go`, `docs/overview.md` and the `pr` exclusion reason in `cmd/lym/sandbox_coverage_test.go`: they name the new verb and the corrected claim.
- `internal/dobbyengine/orphan.go` and `internal/battencli/leftoverpairs.go`: `OrphanView` carries `ReviewPullRequest`, and the orphan notice of a review pair names `lym pr remove <number>` where it named `lym fabric remove`.
  This came from the self-check.

A gate finding then flagged an over-long comment line in `internal/pairteardown/doc.go`, and a third commit splits it into two sentences.

Whether `pairteardown` can import `prreview` without a cycle: it can, since `go list -deps ./internal/prreview` lists no `pairteardown`.
The review's (b) correction of the claims is in the same files.

Tests and red-checks, all through `lym gate test`:

- `TestRemoveReviewPair` (`internal/pairteardown/leftover_integration_test.go`, tier1) has three rows: `RemoveReviewPair` and `RemoveOrphanPair` over a recorded pair, and `RemoveReviewPair` over an unrecorded one.
  The first two assert the pair gone and every ref of the code and records origins unchanged.
  Red-check 1: with `Local: false` in `removeReviewPair`, both removal rows failed on an archive tag pushed to the records origin.
  Red-check 2: with the routing in `RemoveOrphanPair` disabled, the orphan row failed on `archive-owner/pr-7/...` on the code origin and `archive/pr-7/...` on the records origin.
- `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` (`internal/prreview/review_test.go`, tier1) now removes pair `pr-7` through `RemoveReviewPair`.
  It asserts the pair gone, origin's records refs unchanged, no `feature/colleague-weft` branch on origin, and a second `Review(#7)` that makes the pair again.
  Red-check: with `Local: false` it failed with `feature/colleague-weft` and an archive tag on origin's records store.
  The second-review assertion was not red-checked on its own: it passes with the fix and I did not break the local branch deletion.
- `TestOrphans` in `internal/dobbyengine/leftover_test.go` (tier0) has a row for the review pair's notice.
  Red-check: with the review branch of `postOrphanNotice` disabled, the row failed on the `lym fabric remove pr-7` notice.
- Every break was restored, and `git diff` then held only the intended changes.

## Self-check

Forks: all four returned a report, saved beside this file as `round-2-fixer-report.lens-<lens>.md`.

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the dobby's orphan notice names `lym fabric remove` for a review pair: fixed, as above.
  The same finding came from fix-affected-set, MEDIUM, merged.
- fix-affected-set, MEDIUM, the same notice at `internal/dobbyengine/leftover.go:239` and `internal/battencli/overviewdobby.go:102`: disputed, `premise false`.
  Both name kept pairs, and `keptPair` (`internal/dobbyengine/leftover.go:111`) holds only a cancelled run's pair, never a review pair.
- fix-affected-set, LOW, `internal/battencli/cleanup.go:572` and `internal/battencli/resumereconcile.go:130`: no finding, the lens itself named them out of the set, since they concern cancelled runs' pairs.
- fix-consistency, LOW, `internal/pairteardown/doc.go` says "Neither settles a board claim" after `RemoveReviewPair`: fixed, the sentence now reads "None of the three".
- fix-proposal, MEDIUM, a standing pair's own pushes (`lym fabric push`, the detached pair push) can still push the records branch while the pair stands: deferred.
  The review named this fact as unverified, and the fork did not confirm it either: no caller was shown to run for a review pair.
  The texts I wrote claim only that the removals push nothing.
  Closing it needs a decision from the run's parent on whether a review pair's pushes are gated, which is a design call and no fix of this round.
- fix-proposal, LOW, `Snapshot: true` leaves a snapshot tag when the dirtiness check refuses the removal: fixed, `Snapshot: force`.
- fix-proposal, LOW, `lym fabric remove pr-<n>` still removes a review pair and pushes its records branch, and the teardown's rerun text names it: deferred.
  Making `lym fabric remove` refuse a recorded review pair is a design change to an existing verb the review did not ask for; the parent decides whether to ask for it.
- fix-proposal, LOW, the tests did not show whether the local removal leaves the local records branch behind: fixed, the review test now makes the pair a second time over the same pull request and it succeeds.

## Disputed

- fix-affected-set, MEDIUM, sites `internal/dobbyengine/leftover.go:239` and `internal/battencli/overviewdobby.go:102`: `premise false`.
  Evidence: `internal/dobbyengine/leftover.go:111` (`keptPair` is a cancelled run whose cancel kept its pair), and `internal/dobbyengine/leftover_test.go:265` and `internal/battencli/overviewdobby_test.go:125` pin those messages for kept pairs of runs.
  A review pair has no batten run, so it is never listed there.

## Deferred

- F2, carried for a second round: see the reason in the frontmatter.
  Write for the parent: the three hand-written stand-ins for GitHub's answers (`fakeHeads` and the `github.PullRequest` literals in `internal/prreview/head_test.go`, `scriptedHeads` in `internal/prreview/review_test.go`, `stateHeads` in `internal/battencli/leftoverpairs_integration_test.go`) stay until recordings of a closed, a merged and a fork's pull request exist.
  `internal/testkit/ghrec/testdata` holds only `pull-request-edit.json`.
  Whether `ghrec`'s replay serves a recording made outside a `pullrequest` client's scenarios is also unverified.
- A standing review pair's own records pushes (fix-proposal, MEDIUM): see Self-check.
  It leaves the Wish's records bullet open for any push that is not a removal.
- `lym fabric remove` on a review pair (fix-proposal, LOW): see Self-check.

## Rulings

None reached this round.
