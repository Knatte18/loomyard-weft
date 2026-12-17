---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Every asking state has one way out as proposed, but it is not only `the operator answers it in its pane`: an interactive PR-Review session also asks its parent by creel mail and ends its turn, which reads awaiting-input, so the text first names `lym creel post --reply <id>` for a mailed question and the pane answer for anything else."
  - id: F5
    disposition: fixed-differently
    reason: "The first-line cut alone left the label `. The pane's last lines:` at the end of the mailed reason; the cut now trims it too, through `shuttleengine.PaneTailLabel`."
  - id: F6
    disposition: fixed-differently
    reason: "The test drives reviveAndTell as proposed, but its fake session is stalled on an API error with a line that does not land, instead of idle-stalled (no-output), so the same test also covers the multi-line reason of F5."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: `creelengine.LogEntry.RecordsInject` added; `revivePending` marks only injects pending, so a mailed notice no longer blocks an orch's revive. The `postedEvent` constant is gone and the integration test uses `RecordsPost`.
- F2: `orchcli.NotifyAskerHalt` added and used by `tellParent`; the package doc and `askerOrchStrand`'s comment name the route.
- F3: `sendStop` picks the step by cause: clear the input box, close the menu, or wait for or clear the cause the reason names. The orch role's relay sentence now covers closing a menu.
- F4: `stateWayOut` gives every asking state one way out; `idle-stalled` keeps the `lym creel post` one.
- F5: the mail carries the reason's first line without the pane-lines label. The constant is in the new file `internal/shuttleengine/panetail.go`, since `send.go` is at its file-length ratchet.
- F6: the mail test is now `TestReviveAndTell_MailsTheOrchAboveTheRun`.
- F7: `internal/tenderengine/doc.go` and the change description name the fresh, dead and unsettled sessions.
- F8: both comments in `runnotice.go` corrected.
- The change description is updated for F2 to F7.

Tests checked by breaking the covered code; each ran and failed, and each break was restored:

- `TestRevivePending/PostedMailIsNoInject`: with every posted entry marked pending, the mail row read true.
- `TestNotifyHalt_CarriesTheRunsAutonomy`: with the walk starting at the pair itself, the stopped-session notice went to the prime's orch instead of the beam's.
- `TestRevive`, refused-send causes: with the menu case removed, the picker and no-input-box sessions got the neutral step.
- `TestRevive`, stopped sessions: with the old asking split restored, the awaiting-input session got the `lym creel post` step; with the pane-only text, both asking rows failed.
- `TestReviveAndTell_MailsTheOrchAboveTheRun`: with the whole reason mailed, the subject lost the way out; with the label left in, the subject carried it; with `tellParents` removed from `reviveAndTell`, `ParentTold` was false and no mail was posted.

Verification after the last change: `lym gate test --guards` and `lym gate test --tier 1` passed over the changed packages, and `lym loom lint-comments` and `lym loom validate-description` passed.
One earlier tier 1 run reported `internal/tendercli` over its CPU cost baseline (5.8 and 6.4 seconds against 5.7 allowed) with every test passing, at a load average of 16 on 12 cores; the later tier 1 runs passed, and no baseline was raised.

One thing the fix does not cover: when a send fails because the input box holds other text, the reason's first line still quotes that box text, so the mail carries it.
The F1-F2-F5-F6 commit subject says the mail carries no pane text, which overstates that.

## Self-check

- fix-code-correctness, LOW, dangling pane-lines label: fixed.
- fix-code-consistency, LOW, relay rule misses closing a menu: fixed.
- fix-code-consistency, LOW, comments say the asker's route carries only holds: fixed.
- fix-proposal, MEDIUM, a session asking its parent is said to wait on the operator: fixed.
- fix-proposal, LOW, dangling pane-lines label (same as the first line): fixed; the quoted box text it also names stays, as stated above.

## Disputed

## Deferred

## Rulings
