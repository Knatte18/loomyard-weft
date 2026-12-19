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
---

# Fixer report, round 1

## Changes

- **F1** (`530d3c5ef`): the unreadable-record row of `TestSlackBridge` puts a directory at the meeting record's path, so the real `peerservice.ReadMeetings` fails.
  `readySlackBridge` gives the bridge an empty peer link.
  The unverified points of the `fix` key were settled by the run: the lock is taken, the read fails and the row fails once its code is broken.
  Red-checked: with the `readErr` case of `peerLinkStep` disabled, `TestSlackBridge/AnUnreadableMeetingRecordIsRefusedNamingItsError` failed, since the refusal held the `lym peer approve` step.
- **F2** (`340d047cd`): the orch role's Slack file names the link route and who may post.
- **F3** (`b42eeb2e3`): the Held by line under "Across machines" names `internal/creelcli`.
- **F4** (`47b7bcfa6`): the `--wait-reply` flag usage says it marks the message as expecting a reply.
- **F5** (`b230f662a`): `peerservice.MailMachines` replaces `Meeting.CarriesMail`, and both the send gate and the relay call it.
  Of the two choices in the `fix` key, this takes the function.
  `meetingOf` now picks a meeting from an already read list.
- **Self-check** (`b58f11733`): `NewBridgeSender` in `internal/slackengine/export_test.go` reads an empty peer link.
- **Verify failure** (`fe20bc57a`): `TestTwoPeerServicesMeetAndEachRecordsTheOthersOfferAsPending` failed with "alpha dialled no one after its timer fired".
  Cause: a race in the test.
  A timed read skips its dials while the previous round still runs, and the test fired the next timer without waiting for that round to end.
  `Discovery` has an unexported `roundEnded` hook, set through `lymnet/peerservice/export_test.go`, and each of the test's timer fires waits for it.
  Each listening peer is also waited for before the dialling service starts.
  Shown: with a delay added before the round ends, four subtests failed, one with the reported message;
  with the same delay and the fix, the test passed.
  The delay is removed.
  The listener wait was not reproduced as a failure.
  No assertion was loosened.
  This change was made after the self-check, which did not cover it.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the hand-written peer-link error in `internal/slackengine/export_test.go`: fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
