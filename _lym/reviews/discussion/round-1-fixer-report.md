---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "D2's farm bullet and the dropped helper bullet and criterion half are as proposed, but D4 says the scripted table keeps the rows D2 keeps, at least one on each local-attempt path and each end of the budget re-run, instead of the proposed one row per local-attempt path: one row per path would let a card cut the budget path to one row and lose the order checks of its other ends (farm refusal, no verdict, no local slots, local start refused, failed local build), each a fallbackCases() row in internal/gatecli/farmroute_integration_linux_test.go."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The merge is settled as one top-level test of two subtests, each building its own newFarmRig, rather than one flow on a shared rig: both tests call newFarmRig like every live farm test, and the peer-link steps rewrite the sender's record and server policy in place (farmpeerlink_integration_linux_test.go:58) while the own-user steps write that record themselves (farmlink_integration_linux_test.go), so one rig instance is not shared. D7 states each call's skipped-test count from lym gate report's calls entry instead of naming skipped tests, since no lym verb reports skipped test names and closing.go prints only counts. The skip-prerequisite rule and same-host rule are as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer-report — discussion

F10 is `decision`-class and went to the parent; this report leaves it out.

## Changes

- F1 (fixed differently): D2's farm fallback bullet now says the pure farm decisions already have `tier0` tables (`TestFarmRerunCause`, `TestFailOnCarriedToolSkips`, `TestFarmBar`), no fallback function is extracted, and `TestFallbacksOverAScriptedFarm` stays a `tier1` table because its rows assert effect order, with the drop rule and the paths named.
  D2's farm helper bullet and the farm half of the D2 criterion are gone.
  D4's farm bullet keeps the rows D2 keeps on each path and budget re-run end.
- F2: D7 reads lines and counts at the landing's merge base with `git show` and no build, and names tests a merged parent commit adds or removes; D1 and Review: D7 criteria match.
- F3: D2's Bound keeps a `gatecli` step whose `farmcore` case has no row until the row lands; the peer stay-here bullet limits deletion to cases a `TestChoosePeer` row holds and names `TestFarmBar` as keeping the peer-bar rendering.
- F4: D5's `TestFarmPair` bullet adds the non-root, non-farm-user refusal assertion. The refusal text, read at `internal/gatecli/farmssh.go:147`, names the destination's user and the farm user.
- F5 (fixed differently): D4 settles the merge (two subtests, a rig each, own-user skips gating only the own-user subtest), and adds the skip-prerequisite rule; D7 runs both calls on one host and states each call's skipped-test count.
- F6: D6 has a fold card that adds a top-level test delete the tests it folds in the same card.
- F7: D6's hand check covers every D5 deletion the report lists outside the removable set, in the no-coverage list, or not at all.
- F8: D4 keeps the `noFarm` and listener rows of `fallbackCases()` in the live lease flow.
- F9: D4 keeps `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` unmarked, and only rows already in the finalize-marked flows stay there.
- Support log: a Round 1 entry, and Q2 and Q3 updated.

No test was added or changed: the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW, D5's lower-package deletion bullet lacked F3's limit: fixed (D5 bullet now defers a `farmcore` re-check to D2's bound).
- fix-consistency, LOW, Auto-mode line called the merge an unsettled auto-pick: fixed.
- fix-consistency, LOW, support log Turn 2 lines read as still standing: fixed (Round 1 entry names the reversal).
- fix-claims: no findings.
- fix-proposal, MEDIUM, the shared-`newFarmRig` reason does not settle the merge and one rig instance mixes state: fixed differently (see F5).
- fix-proposal, LOW, "one row per local-attempt path" says more than D2 allows: fixed (see F1).
- fix-proposal, LOW, three lines still describe the dropped farm helper: fixed for Q2 and the Auto-mode line; the `PATTERN-file-length` constraint stays, since a non-farm D2 extraction can still add a file under `internal/gatecore/`.
- fix-way-forward, MEDIUM, no verb reports skipped test names: fixed (D7 states skipped counts from `lym gate report`'s `calls`).

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
