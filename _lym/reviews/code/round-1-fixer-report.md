---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed dating is in, with the Farm field down_since. A grace of RedialGrace from that date still sent a run here during a longer deploy (self-check), so a new Farm field updating marks an update's or a deploy's cause, which gets FarmFirstWait instead. The test case is in an existing connected-farm test, not a table row."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "One start time per run counts time queued for slots against the bound, so a long-queued run would not wait out a listener drain (self-check). awaitPeers takes a per-run total of the time spent in its wait loop instead."
  - id: F4
    disposition: fixed-differently
    reason: "The three tier1 tests are named with the call that runs them, and were then run and pass, so the line says they pass rather than that they were not run."
  - id: F5
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Round 1 fixer report

## Changes

Commits `adce9f011`, `bd3000402` and `610a70921`; the description edits are in `_lym/landing/summary.md`.

- **F1:** `lymnet/farmlisten` records `down_since` and `updating` on a held farm.
  `listenerLeaser.Farm` dates the refusal from `down_since`, and `decideRoute` gives an updating cause `farmcore.FarmFirstWait` as its grace.
  The fact the review left unverified: `drop` in `accept.go` discards the whole farm on a lost connection, and the redial starts a new `Farm` with no `Down`.
- **F2:** a farm-first run keeps its wait on a peer whose listener drains.
  The fact the review left unverified: `startDrain` in `drain.go` refuses a queued lease at once.
- **F3:** the farm-first bound covers the run's waits for peers over every placement.
- **F4, F10:** description only.
- **F5:** the `gate_host` setting text.
- **F8, F9:** comments and package doc.

Red checks, each with its code broken and then restored:

- `TestListenerLeaserFarm_AConnectedFarmThatTakesNoRunIsRefused` failed with the refusal dated from `Since` alone, and again with the updating grace set to `RedialGrace`.
- `TestPlaceTier_AcrossPeers/AFarmFirstWaitOnAPeerWhoseListenerDrainsIsKept` failed without the drain keep: the run took local slots.
- `TestAwaitPeers/AFarmFirstRunWhoseWaitIsSpentDoesNotWaitAgain` failed with the first reading counting no time waited.
- The `TestAwaitPeers` rows that wait failed once the loop added nothing to the run's total.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` failed without the `down_since` stamp, and again with the lym push marked as a plain down cause.

The other `markUpdating` call sites, the release push, the fetch and the deploy, have no assertion of their own.

Verification: `lym gate test --guards` passed on the changed packages.
`--tier 1` passed on `lymnet/farmlisten`, and on the three changed flow tests of `internal/gatecli`.

## Self-check

- fix-code-correctness, BLOCKING, the F3 bound counts queue time: fixed.
- fix-code-correctness, MEDIUM, a deploy longer than the redial grace sends the run here: fixed.
- fix-code-consistency, BLOCKING, the F3 bound counts queue time: fixed (same defect).
- fix-code-consistency, LOW, "asks for the farm" left in `farmroute.go` comments: fixed.
- fix-code-consistency, LOW, the package doc omits the drain keep: fixed.
- fix-proposal, BLOCKING, the F3 bound counts queue time: fixed (same defect).
- fix-proposal, MEDIUM, a deploy longer than the redial grace sends the run here: fixed (same defect).
- fix-proposal, LOW, the package doc says every run waits out a young cause: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
