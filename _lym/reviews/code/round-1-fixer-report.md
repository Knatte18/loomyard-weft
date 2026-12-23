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

# Round 1 fixer report

## Changes

- **F1:** recorded the four tmux recordings again from real tmux with `-tmuxrec.write`, and `TestRecordings_RealTmux` passed over them without the flag.
  Dropped the hand-edit bullet from the change description.
- **F2:** `State.PendingResume` and the resume mark now hold the bare pointer; the away line is added when the pointer is typed or returned by the hook.
  Red-checked: the `ResumeContext` table rows and the `HookDeliveredPointer` rows, the new return-after-reload row included, failed with the code broken.
- **F3:** a turn end marks the operator's message as taken before any post, also when the reply is empty.
  Updated the hook's help, the package doc, the `Answered` docs and the change description.
  Red-checked: `StopWithNoReply…` and `StopWhosePostFails…` failed with "answered message = 0; want 5".
- **F4:** `lym slack away` records the away first, then starts the relay through `startRelayForOrch`.
  Red-checked: the renamed refusal row and the two awaited-relay outcome rows failed with the old order.
- **F5:** added the file-length test and its call to `## To check by hand`.
- **F6:** a message older than the operator's return sets no away.
  Red-checked: `AMessageOlderThanTheReturnIsForwardedAndLeavesThemPresent` failed with the comparison disabled.
- **F9:** the stop help names the prime's bring-up and the anchor move.
- **F10:** blast radius is `orch`; `lym loom validate-description` passes.
- **F11, F12, F14, F15:** reworded the stale comment, case names, inventory row and `HookOutput` doc.
- **F13:** restored the order of the restart-cap checks and dropped the unreachable case in `countStartFailures`.

The last `lym gate test --guards` over `orchengine`, `slackengine`, `slackcli`, `shuttleengine` and `orchcli` passed.

## Self-check

- fix-code-correctness, MEDIUM, a pointer sent again after a failed inject kept the old away line: fixed.
  `resentText` renders it anew, and `TestWatcher_ResumeSendErrorResendsOnce` failed with that broken.
  An inject already queued in creel keeps its text.
- fix-proposal, LOW, the same retry path: merged with the finding above, fixed.
- fix-code-correctness, LOW, a message sent after `lym back` but read with it could leave the operator present: fixed.
  A return from Slack is now dated by the command's own timestamp; `AwayCommandsChangeAndTell…` failed with that broken.
- fix-code-consistency, LOW, `internal/slackengine/doc.go` lacked the older-message exception: fixed.
- fix-code-consistency, LOW, `docs/overview.md` lacked the same exception: fixed.

All three forks returned a report.

## Disputed

## Deferred with reason

## Handed to the parent

## Rulings
