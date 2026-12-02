---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Decoupling the review pair's records branch from the head branch's name breaks an invariant fabric holds in many places: fabriccore/health.go:27,93 expects RecordsBranchName(warpBranch), and destroy.go:411,714,827, remove.go:634, checkout.go:64 and reconcile.go:379 derive the weft name from the code branch. Keeping the records off origin needs the review pair's removal to skip the remove child's push, in fabricengine/remoteteardown.go and pairteardown, for every `lym fabric remove pr-<n>` and the orphan teardown. Both changes are a design call for the run's parent: either accept `<head>-weft` adopted and pushed and keep the corrected claims, or open a task that decouples the name and the push. Done this round: part (c), so the review Long, prreview/doc.go and the change description now say the records branch is named after the head branch, is adopted when origin holds it, and is pushed by a removal. The refuse-adoption row was not added, since refusing a live `<head>-weft` would also refuse every pull request whose author is a lym pair."
  - id: F2
    disposition: deferred
    reason: "Replacing the hand-written GitHub answers needs recordings of GET /repos/{owner}/{repo}/pulls/{number} for open, closed, merged and fork pull requests. internal/testkit/ghrec/testdata holds only pull-request-edit.json, which has an open pull request of the same repository. The others would be recorded with `-ghrec.write` against the real test repository, which creates and closes real pull requests; that is an outward-facing act the fixer does not take. Running headOf over a recording also needs a `githubHeads` constructor over a `*github.Client` bound to a ghrec replay, which waits on those recordings. Closing it needs the parent or operator to run the recording, or to accept the gap; the review's own fix says to raise it to the parent when no recording can be made here."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The seam is `dobbyOrphans(prime, boardDir, heads)` in battencli, which `DobbyOrphans` calls with `prreview.OriginHeads`, and the test fills it with a small reader that answers a state per number, since F2's recordings do not exist; this stays a hand-written stand-in until F2 closes. The record is written through `prreview.RecordPair`, exported from `recordPair` so the test uses the production writer. The proposed `HeadReader` filled from recordings was not made, and that part is the deferred F2."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Fixer-report, round 1

## What changed

Commits, in order: F7, F6, F10, F11, F13, then one group commit of F1, F3, F4, F5, F8, F9, F12, F14 and F15 (they share files), then a follow-up for the self-check's findings.

- **F1 (part c).** The review `Long` in `internal/prcli/cli.go`, `internal/prreview/doc.go` and `_lym/landing/summary.md` no longer say the records stay local. They say the records branch is named after the head branch, is adopted when origin holds one, and is pushed when the pair is removed. The change description's opening also says the records branch is not solved. Deferred in code, see below.
- **F3.** `Review` words an `ErrBranchExists` refusal itself (`addFailure` in `internal/prreview/review.go`), names `git branch -D` in the prime only for a leftover with no unpushed commits and nothing holding it, and names reviewing in the worktree that holds it. It never offers `lym fabric checkout`. The review `Long` matches.
- **F4.** `DobbyOrphans` delegates to `dobbyOrphans`, which takes the reader. `TestDobbyOrphans_KeepsAReviewPairWhosePullRequestIsOpen` has two standing review pairs, one open and one closed, and asserts the closed one alone is listed.
- **F5.** `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent` reviews a second pull request on a second pushed branch and asserts the record holds both pairs. The `len(rec.Pairs) != 1` check is gone.
- **F6, F11.** The orphan definition now names the open pull request's review-pair record in `pattern/PATTERN-pair-remote.md` and `internal/dobbyengine/doc.go`. The self-check found the same definition in `dobbyengine/leftover.go`, `dobbyengine/orphan.go` (header and the operator's notice) and `pairteardown/leftover.go` and `doc.go`, which are updated too.
- **F7.** `OpenAgentWithShuttle` logs the child's end with its role, directory and run error.
- **F8.** `dobbyOrphans` drops every record entry whose pair no listed worktree resolves to before any pull request is read.
- **F9.** `OpenReviews` bounds the whole pass with one `headReadTimeout`; once it ends, each unread pull request counts as open and is logged.
- **F10.** The `fabricengine` package doc names `OriginBranch` and `*ErrOriginBranchMissing`.
- **F12.** Blast radius is `hub`; `lym loom validate-description` answers ok.
- **F13.** The `NamedOriginBranchAbsent` row is deleted.
- **F14.** `Review` returns a stat failure that is not "does not exist" wrapped with the path, and keeps the already-stands refusal for a nil error.
- **F15.** `Review` records the pair before the add through the exported `RecordPair`, and a failed add drops the entry again through `forgetPair`. The change description and the package doc say so.

Red-checks, each by `lym gate test --tier 1` with its package and a `-run` filter, the break restored and `git diff` checked afterwards:

- `TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent`: the prune in `RecordPair` made to drop every other entry; the test failed with `review-pair record after #10 = map[pr-10:...]; want pr-7 ... and pr-10`.
- `TestDobbyOrphans_KeepsAReviewPairWhosePullRequestIsOpen`, open-pair keep: `onBoard[slug] = false` in place of true; the test failed with pr-1 and pr-2 both listed.
- The same test's read assertion: the stale-entry filter disabled; it failed with `pull requests read = [1 2 3]; want [1 2]`.

Tier0 and tier1 pass for `prreview`, `battencli`, `dobbyengine`, `pairteardown`, `prcli`, `fabriccore` and `fabricengine`.

## Gate repair

The line-length gate flagged seven comment sites this round added: `leftoverpairs_integration_test.go`, `dobbyengine/doc.go`, `dobbyengine/leftover.go`, `fabricengine/doc.go`, `pairteardown/leftover.go` (two) and `prreview/doc.go`.
Each is now split into whole sentences of under 120 characters; no wording changed.
A follow-up commit holds the repair.
A second gate pass flagged the file header of `pairteardown/leftover.go` as a wrapped break; it is now one sentence per line.

## Self-check

Four forks returned a report each.

- fix-affected-set, LOW: `pairteardown/leftover.go` header and `RemoveOrphanPair`, `pairteardown/doc.go`, `dobbyengine/leftover.go` still define an orphan without the review pair. Fixed.
- fix-consistency, MEDIUM: the same twins plus `dobbyengine/orphan.go` header and operator notice. Fixed.
- fix-consistency, LOW: the change description's order of record and add. Fixed.
- fix-consistency, LOW: the test header comment omits the second review. Fixed.
- fix-code-correctness, LOW: two overlapping `lym pr review` runs in one hub can lose the first one's entry, since the prune treats a recorded pair mid-add as one that no longer stands. Deferred, see below.
- fix-proposal, MEDIUM: the same window, reached through F15's record-before-add order. Deferred, see below.
- fix-proposal, MEDIUM: the F3 message offers `git branch -D` with no warning about unpushed commits. Fixed; the message names a leftover with no unpushed commits.
- fix-proposal, LOW: F4's reader is a hand-written stand-in. Deferred with F2.
- fix-proposal, LOW: no test pins F8's filter. Fixed, with a recorded entry of a pair that does not stand and a check of which pull requests were read.

## Disputed

Nothing.

## Deferred

- F1: see the frontmatter reason; the decision is the parent's.
- F2: see the frontmatter reason; the parent or operator must run the recordings or accept the gap.
- Self-check, concurrent reviews: with F15's order, a second `lym pr review` in the same hub that writes its record while the first's add is under way drops the first's entry, because the prune stats the pair's path. The first pair then stands unrecorded, and the dobby would tear it down after the grace while its pull request is open. Closing it needs a choice the parent should make: drop the prune from `RecordPair`, since F8's filter already ignores a stale entry on read, or hold a lock across the record write and the add, which sits in fabric. Likelihood is low, since it needs two overlapping reviews.

## Rulings

None reached this round.
