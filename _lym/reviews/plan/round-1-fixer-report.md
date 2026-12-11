---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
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
    disposition: fixed-differently
    reason: "The review's way forward for the baseline refusal, that a later day's attempt folds past the skewed commit, is false for a quiet board: the baseline's last commit changes only when a newer commit crosses the cutoff (self-check fix-proposal finding). Card 2 and card 5 instead say the squash holds until a newer commit ages past the cutoff, and that the switch can be turned off meanwhile. The sentinel, the error naming only the mismatch and the card 5 way forward matched on it are as proposed."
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

# Fixer-report, plan round 1

Every edit is in `_lym/plan`; `lym loom validate-plan` answers ok after the last one.
No test was added or changed, so no red-check applies.

## Changes

- F1: card 5 lists `internal/fabricengine_test#builderCallCap` under Edit and says the cap rises by the builder calls of `TestBoltSquash_FoldsOriginAndRealignsBothClones`.
  Card 8 drops the `SeedFabricConfig` use for `configengine#ConfigFile` and `fabriclayout#BoltDir`, and its test writes `bolt_squash: true` with `os.WriteFile` over `newBroadHub`.
  `LoadConfig` reads layers through `os.ReadFile` in `internal/configengine/layers.go`, so the uncommitted write is read.
- F2: card 5 is rewritten so `Bolt.Squash` reads fields and runs actions through `runRule`, and card 2 gains `BoltSquashRule`, `BoltSquashVerdict`, `BoltSquashFacts`, `BoltSquashEnd`, the two action kinds, `OutcomeLeaseRejected` and the tier0 `TestBoltSquashRule` with one row per outcome.
  The overview, card 9's enforcement list and card 2's tier0 sentence follow.
- F3: `BoltSquashResult` embeds `MutationRecord`, copies the recorder's snapshot on every return, and records `KindRemoteBranchUpdated` after the leased push; the guard table gets its row.
- F4, F5, F6, F11: card 9 edits `PATTERN-fabric-core.md`, uses the one label `enhancement`, rewrites the two `### Store housekeeping` lines and corrects the fabric-isolation wording; the overview Shared Decision matches.
- F7: card 6 edits `Important`'s doc comment and gains an ImpactSummary.
- F8: the skip switches end as `BoltSquashFailed`, named by the switch; card 5 notes the hourly retry this causes.
- F9: see the disposition above.
- F10: the switch test sits in `internal/fabricengine/broadsquash_test.go`.
- F12: card 7 drops both nil branches and states the `OwnedElsewhere` reading of an empty owner.
- F13, F14, F15: card 4 drops the detached-HEAD branch, card 1 names m1, and card 3 names `# Two backends`.

## Self-check

- fix-consistency, MEDIUM: the push classes did not match `outcomeClassOf`. Fixed: a new `OutcomeLeaseRejected`, with every other class but done read as refused.
- fix-consistency, LOW: overview Shared Decision on the way forward was stale. Fixed.
- fix-claims, LOW: a dead hedge on the `ErrLeaseRejected` case. Fixed with the class change above.
- fix-claims, LOW: seeding facts before the first answer is not how `runRule` works. Fixed: the reader publishes them as the first field read.
- fix-proposal, MEDIUM: state-changing verbs as re-readable fields. Fixed: each runs at most once and keeps its answer.
- fix-proposal, MEDIUM: the baseline-skew way forward is false for a quiet board. Fixed, see F9.
- fix-proposal, LOW: `KindRemoteBranchUpdated`'s doc names a task branch. Fixed, duplicate of the fix-affected-set finding.
- fix-proposal, LOW: the new actions need data carriers. Fixed: card 2 edits `Action`.
- fix-proposal, LOW: hourly failed attempts with a held skip switch. Fixed as a stated consequence in card 5.
- fix-affected-set, LOW: the kind's doc comment. Fixed with the finding above.
- No fork returned no report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
