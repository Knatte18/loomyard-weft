---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- **F1** (fixed as proposed), commit 8aa3e489b.
  - `internal/creelengine/receive.go`: the `Deliver` doc comment now says that a reply from a strand the forwarded message went to is refused, so that strand answers by posting anew.
  - `internal/creelengine/doc.go`: the same sentence follows the cross-hub reply rule.
  - `internal/creelengine/crosshub_test.go`: the new `TestDaemon_CrossHubDeliver` row is `AReplyFromTheStrandTheAnsweredMessageWasForwardedToIsRefusedAndLeavesTheWaitOpen`.
    It starts both daemons, and rcvAlpha posts to alpha with a wait.
    The row waits for the inbound entry on ly, then forwards the unread message from alpha to beta through `VerbForward`.
    It moves the test process into beta's pane in the strand listing and replies as beta through `VerbReply`.
    Then it moves the test process back to alpha's pane, because the log helpers claim alpha.
    It asserts the following:
    - ly journals `outbound-returned` with a reason containing `never sent to ly:beta:driver`.
    - lyt stores no inbound message.
    - The asking post's wait is still open.
  - The review left two facts unverified, and the code settles both.
    Linux identity comes from the pane, so the forwardee's reply needs beta's listing to hold the test process's pid.
    The reply goes through `VerbReply` on the sending rig's client.
  - Red-check: I removed `|| sent.To != mail.Sender` from `receive.go:157` and ran the row through the gate.
    It failed with `crosshub_test.go:378: timed out waiting for 1 outbound-returned entries in the log`.
    I restored the check, and `git status` was clean afterwards.
- Self-check wording fix, commit bc9a7ada7: in both doc sentences, "the receiving hub" became "the replying hub". Inside `Deliver`'s frame, "receiving" could be read as this hub.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal, LOW: in `Deliver`'s frame, "the receiving hub" reads as this hub. Fixed, commit bc9a7ada7.
- fix-code-consistency, LOW: the forward help (`internal/creelcli/cli.go:591-592`) and the `Forward` doc do not warn a forwardee that its reply to cross-hub mail returns. Disputed, ground premise false. The fix-check rubric says a proposal of a further improvement the review never asked for, which the fix did not make worse, is not a finding. The review and its ruling ask only for the `Deliver` doc, the `doc.go` line and the test row, and the fix left the forward help and doc unchanged.
- fix-code-consistency, LOW: the machine-mail twin (`machineinbound.go:93`) refuses a forwardee's reply in the same way and has no matching doc line. Disputed, ground premise false, on the same rubric rule. The lens itself notes that the ruling names only the cross-hub path, and the fix did not touch the machine-mail docs.

## Disputed

None of the review's findings.

## Deferred

Nothing.

## Rulings

No parent ruling reached me this round.
