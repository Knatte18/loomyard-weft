---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed rule, placements and removal of the hand-off to Plan are all in D5. The rule also has four bars the proposal left out, each found while placing every subtest. Each fake clock keeps every wait it was handed (creelfake Clock.After), so a step that awaits or advances a wait cannot share a clock. A delivery-wide fault (SetSendError, SetInterruptError) reaches every strand. A program's mailbox and the hub's orch are hub-level and not pair-scoped. Delivery records such as Interrupts and Commands list every strand. The D5 rationale is also corrected: few steps share, so most of the hub-copy cut comes from D6."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Round 2 fixer-report — discussion

## Changes

- **F1**, fixed differently, in `_lym/discussion/decision-record.md` D5 (the `internal/creelcli` bullet), the D5 rationale and the D5 acceptance criterion.
  - D5 now states what a daemon carries beyond `hubgeom.CreelGeometry`'s paths:
    - its start options (`cli_test.go:411-441`);
    - the journal's one id counter (`fold.go:318`);
    - the per-rig client clock and seam.
  - It states the rule for the shared hub: the reviewer's bars plus four more, which are no clock wait, no delivery-wide fault, no program mailbox and no hub-level strand.
  - It places every `TestCreelCLI` subtest, by line, on one of these:
    - the shared hub and daemon;
    - a hub of its own, giving the reason;
    - the cross-hub or `hubs` setups;
    - no hub at all.
  - The old "the plan reads each subtest's setup" hand-off is gone, and so is the separate sentence on hub-level state. The placement list now covers both.
  - The rationale no longer claims that the shared hub removes most of the git calls.
  - The acceptance criterion now refers to the steps D5 places on the shared hub and the steps it places apart.
- **F2**, fixed as proposed, in D3's `internal/boardengine` skip bullet and the D3 acceptance criterion.
  - The `BOARD_SKIP_GIT` row pins `SetOwners`'s branch and sits in the concurrent-writer flow.
  - The `BOARD_SKIP_PUSH` row pins `Board.writePushed`'s branch and sits in the push and replay flow.
  - Neither row reaches `commitBoardWriteAndPush`.
  - The host flows' top levels never call `t.Parallel`.
  - The self-check corrected two line references the proposal carried, to `board.go:488` and `statuspushed_integration_test.go:184`.
- **F3**, fixed as proposed, in D4 and the D4 acceptance criterion.
  - D4 names the builders the rig replaces: `newRig`, `newHookRig` and `addHub`, plus `orchRig`, which the self-check added.
  - It names the builders that stay: `newSmokeHub`, `newBrokerHub` and `newStubbedDelivery`.
  - The unverified fact is settled from `delivery_test.go:187-197`. `newStubbedDelivery` builds no hub and wires stubs into the delivery of a hub its caller passes, so it stays.
  - The self-check restored the guarantee that every helper of `smoke_helpers_test.go` stays unchanged.
- `_lym/discussion/support-log.md` has a Round 2 entry saying which earlier resolution each fix replaces.

No test was added or changed, so nothing was red-checked.

## Self-check

- fix-consistency, MEDIUM: D4 dropped the guarantee covering every `smoke_helpers_test.go` helper. Fixed: D4 again keeps every helper of that file unchanged.
- fix-consistency LOW and fix-proposal LOW, merged: `orchRig` was neither replaced nor kept. Fixed: D4's list of replaced builders names `orchRig`, and D5 says "the steps `orchRig` builds today".
- fix-claims, LOW: `board.go:487` should be `:488`. Fixed.
- fix-claims, LOW: `statuspushed_integration_test.go:183` should be `:184`. Fixed.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
