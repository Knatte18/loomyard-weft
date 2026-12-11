---
round: 2
ledger:
  - key: crosshub-reply-deliveredto-breaks-older-binary-confirm
    rounds: [1]
    status: resolved
  - key: summary-older-daemon-claim-false
    rounds: [1]
    status: resolved
  - key: merge-danger-door-two-way-for-wire-format
    rounds: [1]
    status: resolved
  - key: machine-path-reply-check-left-unruled
    rounds: [1, 2]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: deliver-doc-overstates-confirm-vouch
    rounds: [1]
    status: resolved
  - key: refusal-way-forward-names-replier
    rounds: [1]
    status: resolved
---

Round 1 opened six findings. Round 2 resolves five of them.
The gating mixed-binary break is closed because ReplyWith now sets DeliveredTo only on a forwardee's reply.
The older-daemon claim in the change description, the Merge danger door, the Deliver doc and the refusal's way forward are all fixed.

The machine-path decision was settled by the arbiter, who accepted the gap.
One item is still open: the change description's Mail across machines bullet has to be rewritten as the ruling directs.
The rewrite drops the struck reason, which said a forwardee that is no orch cannot reply across machines in any case.
It states that a forwarded-to orch's reply is still refused, because the Slack relay's envelope carries no holder field.
It also adds a What changes bullet for the machine guard's new way forward, which commit b132004 introduced.
This is a mechanical text fix, so it does not gate.
