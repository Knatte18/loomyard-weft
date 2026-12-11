---
round: 1
ledger:
  - key: crosshub-reply-deliveredto-breaks-older-binary-confirm
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: summary-older-daemon-claim-false
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: merge-danger-door-two-way-for-wire-format
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: machine-path-reply-check-left-unruled
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: deliver-doc-overstates-confirm-vouch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: refusal-way-forward-names-replier
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 opened six findings against the cross-hub DeliveredTo change.

The gating one is the mixed-binary break: every cross-hub reply now journals a non-empty DeliveredTo, an older asking daemon's confirm drops the field, and the upgraded hub's Confirm then refuses every reply.
The suggested fix is to set the field only on a forwardee's reply. That changes the wire contract, so the fix needs a fresh review.
The change description's claim about older daemons follows from that fix and has to match whichever way it goes.

The Merge danger door should read one-way, because the HubMail wire format and the journal's outbound records gain a field.
The machine-inbound path keeps the old reply check. Whether to build it or to record the gap, including the orch forwardee, is the parent's choice.
Two LOW comment and message fixes remain: the Deliver doc overstates what the confirm vouches for, and the refusal's way forward names the replier instead of the asker.
