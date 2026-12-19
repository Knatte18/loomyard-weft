---
dispositions:
  - id: F1
    disposition: ruling
    reason: "The parent ruled option (b): the triage-start card keeps all six of boardcli's refusals as rows of TestTriageStart over its one hub and drops the claim that they are boardengine's guard. Carried out in full."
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
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "originOwners is not named as staying, since statuspushed_integration_test.go does not use it, and teardownRecorder moves into the reconcile flow's file rather than hubtemplates_integration_test.go, since only the reconcile file uses it."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "DifferentEntriesChangedOnTheTwoSidesBothLand already holds the merge, which left the old card 3 with no tracked change, so the card is removed rather than kept empty."
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed-differently
    reason: "judgeTentedSend takes the way-forward function and calls it only on a refusal, rather than returning a bare refuse flag, so the table still asserts each refusal's whole text as D2 requires. RelaunchWayForward reads nothing (internal/creelcli/tenting.go:176)."
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

# Plan review round 1: fixer report

## Changes

Card numbers below are the new ones. `lym loom remove-card 3` moved every later card down by one, so the review's card N above 3 is card N-1 now.

- F1 (ruling): card 12 keeps all six triage-start refusals.
- F2: card 4's row list gained the commit contents, the three refusal cases and the registration repeat and pulled clash.
- F3: card 14 moves the hook wake decision into `judgeHookWake`, with its own rows.
- F4: cards 17, 19 and 24 cut subtests by hand against named holders; cards 8, 12, 17, 19, 24 and the overview's deletion decision rest the proof on the rule map.
  The second report run stays, as the parent's decision orders, but is no longer called proof that a deleted rule is held.
- F5: every card that lacked an edge to card 1 has one; card 8 also gained an edge to card 2, which the plan check asked for.
- F6: card 18 states that each listing replaces the strand list.
- F7: card 13 carries `paneOfPeer`'s `unreadable` result, with a row per cause.
- F8: card 24 keeps the `OverTheCap` case.
  The reaction it asserts is the relay's own length check (`creelBodyLimit` in `internal/slackengine/inbound.go`), not a refused post as the finding says.
- F9: card 11 names the file and the two rows, and writes its rule-map lines into its commit message.
- F10: cards 3, 4 and 6 name the helpers that stay, move or go, with the call chain corrected.
- F11: card 11 lists the four strand helpers.
- F12: every card that creates a test names its file.
- F13: card 3 rewrites `boardtest/doc.go` without the build tag or the per-source-file claim.
- F14: the old card 3 is removed; card 5 names the existing replay row and card 4 the existing tables' rows.
- F15: card 16 folds `newFlaggedEnv` into `newEnv` and moves `newHubPair` with `hubPair`; it gained an `ImpactSummary`.
- F16: card 13's judge signature changed.
- F17: card 22 returns one ordered list of `forwardedStep`.
- F18: card 15's orch-hold row uses senders that reach the orch refusal.
- F19, F20: card 4 updates the `export_test.go` header and removes the two emptied files.

No test or production code changed, so no test was red-checked and no gate ran.
The plan passes `lym loom validate-plan` with informational findings only.

## Self-check

- fix-claims, MEDIUM, the answered-ring row states a bound the code does not hold: fixed, the row now says while its waiter is live.
- fix-claims, LOW, broken code span in card 11's repoint sentence: fixed, merged with the consistency finding below.
- fix-claims, LOW, card 18's list of shared-hub steps omits the three with no daemon: fixed.
- fix-consistency, LOW, card 17's index line and the cut cards' intros still say the report names every deletion: fixed.
- fix-consistency, LOW, broken code span in card 11: fixed.
- fix-consistency, LOW, card 12 attributes keeping `TestTriageStart` whole to D5: fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.
  It left F2's assertion search past `ownerset_integration_test.go:369` and F3's rematch of the `TestScheduler_HookWake` cases unchecked.

## Disputed

## Deferred

## Handed to the parent

## Rulings

- F1: the parent ruled option (b), recorded under "Added after Discussion (parent, 2026-12-19): TestTriageStart keeps its six refusals as rows over its one hub".
  The ruling asks that card 13 (now card 12) keep all six refusals as rows of `TestTriageStart` over its one hub and drop the claim that they are `boardengine`'s guard.
  Done in full: card 12's step 3, intent, rule-map sentence and impact summary, and its Card Index line.
  The six already exist as subtests, so no test changes. Nothing was flagged back to the parent.
