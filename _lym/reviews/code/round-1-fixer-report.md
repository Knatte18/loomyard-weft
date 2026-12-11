---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal changes the signatures of bridgeText and peerSays, which over thirty call sites in bridgein_test.go use, to cover one envelope. Instead the receive subtest posts a literal envelope line with reply-to and delivered-to, and the send subtest's second message carries ReplyTo and DeliveredTo against a literal expected envelope. Both pin the wire format literally and leave every other call site as it was."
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
---

## Changes

- **F1** (fixed differently, commit `cf0095d39`).
  `TestBridgeReceive/AReplyOfThePinnedAppIsDeliveredOnceWithItsReplyToAndDeliveredToAndARereadDeliversNothingNew`, renamed from the first delivery subtest, posts `id=7 reply-to=3 delivered-to=ly:orch-2` as a literal envelope line and asserts the whole delivered `MachineMail`, `ReplyTo` and `DeliveredTo` included.
  `TestBridgeSend/OrchWhoseButtonIsOffIsReportedButtonOffAndAnotherOrchsReplyStillPostsWithItsReplyToAndDeliveredTo`, renamed from the button-off subtest, gives the other orch's message `ReplyTo: 4, DeliveredTo: primeOrch` and expects `id=2 reply-to=4 delivered-to=ly:orch` in the posted envelope.
  The proposal's `bridgeText` and `peerSays` argument was not added; see the reason in the frontmatter.
  Red-check: with `DeliveredTo: envelope.DeliveredTo` removed from `deliver` (`internal/slackengine/bridgein.go`) and `DeliveredTo: message.DeliveredTo` removed from `sendOne` (`internal/slackengine/bridgeout.go`), both subtests failed in tier0:
  the receive one at `bridgein_test.go:261` with `DeliveredTo: ""`, the send one at `bridgeout_test.go:240` with an envelope lacking `delivered-to=`.
  Both breaks were restored and `git diff --stat` showed only the intended files before the commit.
- **F2** (fixed): `_lym/landing/summary.md`, Design decisions, says an older relay passes over a forwardee's reply with no notice, and that before this change such a reply was refused with a notice.
  The self-check reworded the proposal's timeout clause; see below.
- **F3** (fixed): `_lym/landing/summary.md`, What changes, gains a **Docs link.** bullet naming the corrected link and the broken docs-link test.
- **F4** (fixed, commit `df78f8fc0`): an empty commit carries the `Root-Cause:` trailer as proposed.
- **F5** (fixed): the Tests bullet now reads that `TestStore_MachineInbound` extends two existing rows, one per side.
- **F6** (fixed, commit `f0c88ce5e`): the `ParseBridgeMessage` doc sentence now reads that delivered-to may follow a reply-to and no other field.

The summary edits sit under `_lym` and are left uncommitted for the loop; `lym loom validate-description` answers ok.
The bridge tests (`TestBridgeReceive`, `TestBridgeSend`, `TestBridgeMessage`) pass in tier0, and `lym loom lint-comments` against the merge base answers ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the summary's Tests section did not name the extended relay subtests. Fixed: a bullet now names `TestBridgeReceive` and `TestBridgeSend` and what each covers.
- fix-proposal, MEDIUM: the F2 text said the asker's wait ends by its own timeout, but a wait may have none (`internal/creelengine/doc.go:309`). Fixed: the sentence now says the wait does not end with the answer until that machine is upgraded.

## Disputed

None.

## Deferred

None.

## Rulings

None.
