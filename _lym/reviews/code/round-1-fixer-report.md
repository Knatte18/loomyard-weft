---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The failed outcome is set only on an entry with no outcome, not on every standing entry. A conflict entry is already outside every batch and the decision record keeps its outcome until it lands alone; overwriting a failed entry would lose the chain commit the batch gate failed on."
  - id: F4
    disposition: fixed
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
---

# Fixer report, code review round 1

## What changed

- **F1.** The leader's step 1d and `judgeMember` read the attempt record through `holdsFixerChange`; a run with a baseline, or an undecodable record, neither leads nor joins a batch. Rows for a leader and a member.
- **F2.** `setPullRequestMode` is a `queueHub` method and replaces the three `Mode` closures. The mode-changes-between-reads row wraps the production seam. The land-blocker row builds a pawl run with a child pair. The parent-owner row wraps the production `ParentOwner` seam and writes the prime owner with `boardengine.SetOwners` around the member's read only, since the leader reads the same parent.
- **F3.** `keepOutOfBatches` runs before both `freeLock` calls that precede a fixer or fix review.
- **F4.** `MarkMember.TaskHead` and a new `Store.SetLanded`, which writes the landed outcome under the entry's lock only while the entry names that head. `landPrefix` uses it too, since a rejoin between the mark and the outcome write had the same defect.
- **F5, F11, F12, F13.** The orch role file, the gate-slot pattern and `Finalize.Call`'s doc comment, the cache list and the package tree. `PATTERN-landing` and `landingshed/doc.go` state the F1 and F3 behaviour.
- **F6, F7, F8.** New rows in the queue tables, `TestRunCommitsAhead`, `TestNewestLandingOf` and the anchor queue table. "The marked read" of F8 is covered as `RunCommitsAhead` over a detached, marked pair with an unset and a pruned upstream. The held-link exclusion F6 names has no observable effect (see Self-check).
- **F9.** `originTargets` lists a marked detached pair under the marker's branch. `originMover.move` and `DropLocal` leave its code worktree alone. The unverified points, as read: entry classification takes its slugs from `pairs`, and the paths that act on HEAD are `ffWorktree` and `DropLocal`'s reset.
- **F10.** Both `ParentHolds` fills answer false for a commit the repository lacks. A row for each fill.
- **F14.** The test's doc comment names the row and `spentFixerSeats`.

No existing assertion was widened or removed.

A later repair rewrapped two comments this round added, `Entry.Commit`'s doc in `landingqueue/queue.go` and the queue test's file header, so each line is a whole sentence under 120 characters. It changes comments only.

Verification: `lym gate test` passed on tier1 for `landingqueue`, `landingshed`, `loomcli`, `fabricengine`, `fabriccli`, `cmd/lym`, `orchengine`, `runpusher`, `pairteardown` and `battencli`, and on tier0 for the packages with guard tests. Those runs preceded the comment repair, after which only `go vet` on `landingqueue` and `loomcli` was run. Tier2 was not run. The new rows were not run against the unfixed code, so none was seen failing.

## Self-check

- fix-consistency, LOW, `OutcomeFailed` and `Entry.Commit` docs omit the fix review: fixed.
- fix-consistency, LOW, the `ReconcileOrigin`, `originTargets` and `DropLocal` docs: fixed.
- fix-consistency, LOW, the role file reverses the push and the done mark: fixed.
- fix-consistency, LOW, the queue test's file header and the hand-written origin seam: header fixed; the seam is deferred (below).
- fix-consistency, LOW, `PATTERN-landing`'s Alone bullet: fixed.
- fix-proposal, LOW, the failed outcome stated unconditionally: fixed.
- fix-proposal, LOW, an unreadable detached worktree fails every reconcile: fixed, with a row.
- fix-affected-set, MEDIUM, `PullRequest.Origin` is still hand-written: deferred (below).
- fix-affected-set, LOW, no row for a chain shorter than two: fixed.
- fix-code-correctness, LOW, the fix review's `keepOutOfBatches` call is untested: fixed.
- fix-code-correctness, LOW, the held row passes with the exclusion dropped: disputed, `every fix worse`. A held run has no commit in the chain, so `landPrefix` (`internal/landingshed/finalize_batch.go`) never judges or lands it whether or not it is marked left out; no test can observe the mark, and dropping it would keep a run with no commit among the members.
- fix-code-correctness, LOW, the same unreadable detached worktree: fixed with the fix-proposal one.

## Disputed

None of the review's findings.

## Deferred

- **Hand-written `PullRequest.Origin` in the queue test** (self-check, not a review finding). The pull-request rows replace `Origin` with a closure that says the origin is on GitHub, now through the `githubOrigin` helper. F2 named `Mode`, `LandBlockers` and `ParentOwner` only, and the older trail row already did this. Setting the real remote URL to GitHub would change the config every worktree of the hub shares, and these runs fetch from that remote. A `url.insteadOf` rewrite might avoid that, but I did not check whether the production read would then see the GitHub URL.

## Rulings

None.
