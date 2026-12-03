---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The reset runs under the parent lock, but the head read in the AheadByOnly seam stays outside the hold: the reset already refuses a branch whose head differs from the one read before the judgement, and that check now runs under the lock, so a landing before the hold is refused and none can happen during it. The lock is taken without waiting, so the pusher and the dobby tick cannot deadlock with or stall behind a landing; a lock that is not free records the push as held back and a later pass resets."
  - id: F2
    disposition: deferred
    reason: "The task's entry asks for CPU-seconds and git process count before and after one run listing. The decision record's added entry prescribes `lym beam status -vv` for it. Six such calls under strace (three installed lym, a clean build of main commit 7c522b881; three a build of this branch at c425ab716) each exited 0 and started 0 git processes: with the prime's dobby live, that command reads the run list the dobby last wrote and, with every run its own, reads no run for the hub count. So the command makes no run listing read, and neither the counts nor the earlier CPU table measures the change. The counts and this account are in the change description. To close: the parent either accepts that no before-and-after figure of a run listing exists, or records a decision allowing a measurement of a call that does read runs (such as a status read while the dobby is not live), with an installed lym before and a branch build after."
  - id: F3
    disposition: fixed
---

# Round 2 fixer report

## Changes

- **F1** (`internal/runpusher/parentseams.go`): the `ResetToOrigin` seam now calls `resetUnderParentLock`, which takes the branch's parent lock from the store under `parentlock.Dir(fabriclayout.BoltDir(hubPath))`, runs `fabricengine.ResetParentToOrigin` and releases it.
  It makes one attempt through `Store.Acquire` with a `Paused` hook that answers true, which removes the ticket, so no waiter is left in the queue.
  The review's unverified points: `Acquire` waits with no limit unless paused, so a waiting acquire could stall the caller behind a landing; the single attempt avoids that.
  Updated the seam's doc and the held-back way forward in `internal/runpusher/parent.go`, and the package doc in `internal/runpusher/doc.go`.
  Replaced the change description's sentence about the lost landing.
  Red-check: `TestParentPush/ARefusedResetIsRecordedAndMadeAgain` (tier 1) gained a step under a held parent lock.
  With the seam calling the reset directly it failed with `failed-push records = []; want one held-back record`; that failure is fatal, so the later head and waiter assertions of the step were not reached in the broken run.
- **F2** (change description only): added a table of git processes, tmux processes and load for six new calls, and stated that the calls read no run.
  The branch binary was built into the cache directory the decision record names and removed with it afterwards.
  The six calls are additional to the six the earlier CPU table records.
- **F3** (`internal/fabricengine/remove.go`): `inspectPair` takes the checked-out branch as the slug's own when it is one of the slug's pair names, or when no pair name is left locally and it names the slug under another prefix.
  The review's unverified point: a pair made under an earlier prefix with no current pair name left locally takes the second arm, the same suffix test as before.
  Reworded the "another slug" condition in the comments of `remove.go`, `fabriccore/removal.go`, `fabriclayout/verbresults.go`, `fabriccli/fabric.go` (help text), `fabriccli/doc.go` and `docs/overview.md`, and in the change description.
  Test: `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` now runs the checkout case as two rows; the new row, `AfterACheckoutOfAColleaguesBranchNamedAfterTheSlug`, sets the prefix `me/`, since an empty prefix never trims `knut/`.
  Red-check (tier 1): with the old suffix-only condition the new row failed, with the slug's own branches left on origin, origin's `knut/remove-checked-out` deleted and `OwnBranch` empty.
- Gate repair: a comment on `inspectPair` in `internal/fabricengine/remove.go` that wrapped inside a sentence is now two sentences, one per line.
  Committed on its own; no behaviour changed.
- Last gate run, after that repair, tiers 0 and 1 over `runpusher`, `loomcli`, `fabricengine`, `fabriccore`, `fabriccli` and `fabriclayout`: 4733 passed, 0 failed, 13 skipped.
  `lym loom validate-description` reports ok.

## Self-check

- fix-consistency, LOW, `fabriccore/teardownjob.go` still states the "another slug" condition: fixed.
- fix-consistency, LOW, `fabriclayout/origintypes.go` states the same: fixed.
- fix-consistency, LOW, the change description states as fact that the earlier CPU calls read no run: fixed, now marked as inferred.
- fix-affected-set, LOW, the same two stale comments: fixed (merged with the first two).
- fix-proposal, LOW, an earlier-prefix pair beside a leftover pair-name branch reads as checked out elsewhere: disputed, every fix worse.
- fix-code-correctness, LOW, the reset's lock record carries the slug and pair path a beam run's lock lookup matches on: fixed, the record names no pair path.
- fix-code-correctness, LOW, the same earlier-prefix case: disputed, every fix worse (merged with fix-proposal's).

## Disputed

No review finding is disputed.

- Self-check, earlier-prefix pair beside a leftover (fix-proposal and fix-code-correctness) — `every fix worse`.
  The local branches of that state are the ones a checkout onto `<other>/<slug>` leaves: a current pair name with a local branch, and a checked-out branch ending in the slug with a records branch (`internal/fabricengine/remove.go`, `inspectPair`).
  Reading the suffix first brings F3 back, and the red-check run showed its cost: origin's colleague branch deleted (`internal/fabricengine/broadflows_test.go`, the `AfterACheckoutOfAColleaguesBranchNamedAfterTheSlug` row).
  In the disputed case the leftover's code branch still goes through the unlanded-work gate and its records tip is tagged first.
  The limit is now stated in the change description.

## Deferred

- **F2**: see the disposition's reason.
  Nothing in the repository changes for it; it needs the parent's decision on the measurement.

## Rulings

None.
