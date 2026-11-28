---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "A Held own link takes card 7's landHeld path instead of freeing the lock as for a needed session, and the held re-read runs before mergeNeedsSession. The proposal freed the lock for a Held link, which disagrees with takeBatch's own held read and card 7's actOnOutcome held bullet (\"whatever the entry says\") and costs a needless lock round trip."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "UpstreamLacks reads the upstream state as localBranch.lacks does (unset lacks every commit, pruned lacks none) instead of reading every absent tracking ref as lacking. pusherreads.go:79-88 reads a pruned tracking ref as lacking none, so the proposal's rule would write ledger landings for a branch origin ended."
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

# Round 1 fixer report — plan

## Changes

The card numbers below are the new ones.
Card 10 (resume-restores-detached) moved ahead of the batch leader, so the leader is now card 9, the bisection card 10, the backstop card 11 and the docs card 12.

- **F1:** in card 7, envkit's `TestNilSeams_ReportsExactPaths` and `TestNilSeams_SkipsNilLegalPaths` moved from **Uses:** to **Edit:** and joined the list that gains `//lym:seam internal/landingqueue#BackstopSeams`.
  The search is now `grep -rn`, one line per marked test.
  Card 9 makes the same move and names both tests among those that gain `//lym:seam internal/landingshed#DetachDeps`.
  Card 9 has no search of its own and points at card 7's.
- **F2, fixed differently:** card 9's `takeBatch` first re-reads `parentHoldsWork` after `syncParent`, and a held leader takes `landHeld`.
  It then asks `mergeNeedsSession`, and one that needs a conflict session frees the lock and runs `mergeUnlocked`.
  In `Landing the prefix`, chain commit 1 is always the leader's.
  A leader's own link that comes back `Conflicted` or `Held` sets no outcome and builds no chain: a `Conflicted` one frees the lock, and a `Held` one takes `landHeld`.
  The proposal freed the lock for a `Held` link too, which disagreed with the card's own held read.
  Card 10 gains the k = 0 sentence, and `TestFinalizeQueue_LandsABatch` gains both proposed rows.
- **F3:** card 2's **Edit:** gains `cmd/lym#gitrepoPinnedRunBoundMethods`, with a sentence that `WriteCommitTree` joins that list.
  The message is passed as `-m <message>` through `runChecked`, and the ImpactSummary names the list.
- **F4:** card 7's **Edit:** gains `internal/landingshed#parentMergeTip`.
  The Intent says it runs the backstop right after its `guard.ensure`, on the paths where the tip read takes the lock, prunes nothing and returns a backstop error.
  The proposed row was added, and the ImpactSummary names the edit.
- **F5:** the card moved with `lym loom insert-card 8` and `lym loom remove-card 11`, and the old card's content was written into the new `08-resume-restores-detached.md`.
  The prose mentions the verb left were fixed by hand: the overview's Applies-to lines, card 4's "(card 8 and card 9 word those stops)" and "(card 8)", and card 9's "card 8's shed restore".
  The overview's flow sentence was reordered.
  Card 8's `TestFinalizeQueue_ResumedDetached` builds its chain commit with card 3's `BuildLandingChain`.
  A new sentence says the card takes nothing from cards 9 or 10.
  The move made `validate-plan` raise `uses-later-target`, so three Uses lists lost entries a later card now edits:
  - card 3 lost `internal/fabricengine/doc.go`;
  - card 6 lost both `TestNilSeams_*` tests;
  - card 8 lost the reflective seam tests.
  Card 8 adds only a func field, so it needs no new seam marker.
- **F6:** card 7's Join paragraph says a failed read writes no entry and the decision under the lock then halts on it.
  The row now halts with `LandingStopPrefix`.
  Card 9's twin, "skipped for a GitHub need or a failed read", lost "or a failed read".
- **F7, fixed differently:** card 7's and card 11's `UpstreamLacks` read the upstream state as `localBranch.lacks` does: an unset upstream lacks every commit, a pruned one lacks none, and neither returns the ref read's error.
  Card 11 gains the proposed row, worded as a parent with no upstream configured.
  The proposal read every absent tracking ref as lacking, which pusherreads.go:79-88 contradicts for a pruned one.
- **F8:** card 9 says that under `Deps.PushSkipped` the leader writes and removes the mark and sets each entry `landed`, but calls no `WriteLedgerLanding`.
  Card 7's `WriteLanding` is a no-op under `pushSkipped`, and the proposed row was added.
- **F9:** card 8 wraps the restore error in both sentinels.
  The step driver's existing branch then classifies it, and the `TestLockedCheck_RefusesUnderTheRunLock` rows assert `errors.Is` for both.
- **F10:** card 7's backstop-error row reads "runs no merge under the lock and makes no parent-side merge".
- **F11:** card 4's checkouts run through `gitexec.Run` in the code checkout, as `leftovers.go` does.
- **F12:** card 4 moves `internal/fabricengine/doc.go` to **Edit:** and rewords its sentence on the three reads to name the detach marker.
  The ImpactSummary says so.
- **F13:** each new test function now names its file:
  - card 4's push test sits in `detach_integration_test.go`;
  - cards 8 and 9 put their loomcli tests in `landlocally_integration_test.go`;
  - the `landingshed_test` tier1 tests of cards 8, 9 and 10 sit in card 7's `finalize_queue_integration_test.go`.
- **F14:** card 8 and card 9 each gain the sentence saying why their criterion is planned in `internal/loomcli`.
- **F15:** card 3 drops `maxLandingWalk` and the 501-commit row, and `NewestLandingOf` walks the whole first-parent history in one `git log --first-parent` read.

After these changes and the self-check's, `lym loom validate-plan` returns `ok: true`.

## Self-check

- fix-claims, MEDIUM, `parentMergeTip` does not take the lock on every path: fixed. The sentence now says the backstop runs on the paths where the tip read takes the lock.
- fix-claims, LOW, "needs only" overstated card 8's dependencies: fixed. The sentence now says the card takes nothing from cards 9 or 10 and names what it builds on.
- fix-affected-set and fix-consistency (merged), MEDIUM, card 11's backstop writes landings under the push skip: fixed. `WriteLanding` is a no-op when `fabricengine.EnvSyncOptions().SkipPush` holds, the value `wireLanding` passes as `pushSkipped`. A row was added.
- fix-consistency, LOW, card 8's test needs `CheckoutDetached` and `WriteDetachMarker`: fixed. Both, plus `DetachState`, were added to its Uses.
- fix-consistency and fix-proposal (merged), LOW, a `Held` own link disagreed with `takeBatch`'s held read: fixed. A `Held` own link takes `landHeld`.
- fix-consistency, LOW, the ImpactSummaries of cards 7 and 4 were stale: fixed.
- fix-proposal, MEDIUM, F7's absent-ref rule misreads a pruned upstream: fixed by reading the upstream state as `localBranch.lacks` does, in cards 7 and 11.
- fix-proposal, LOW, `ErrLockedCheckRefused`'s doc goes false: fixed. Card 8 edits `internal/shedengine#ErrLockedCheckRefused` and `internal/shedengine/doc.go` so they cover a refusal by `LockedCheck` or `Restore`.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
