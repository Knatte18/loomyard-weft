---
round: 2
ledger:
  - key: ordering-rule-misses-drafts-in-one-batched-offer
    rounds: [1]
    status: resolved
  - key: level-flap-step-reads-mail-before-window
    rounds: [1]
    status: resolved
  - key: released-draft-guard-misses-batched-offer-line
    rounds: [1]
    status: resolved
  - key: batch-only-covers-drafts-due-at-same-tick
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: send-doc-promises-run-or-slug
    rounds: [1]
    status: resolved
  - key: batched-offer-event-names-no-draft
    rounds: [1]
    status: resolved
  - key: unpark-makes-draft-due-without-window
    rounds: [1]
    status: resolved
  - key: kind-and-stencil-docs-describe-one-draft
    rounds: [1]
    status: resolved
---

Round 1 opened eight keys; round 2 resolves seven of them.
The one left open is the batching rule.
Round 1 filed it as a parent decision; the arbiter then ruled option (b) in scope:
every waiting draft offer falls due together once none has changed for the quiet window,
and a cap of three windows on an offer's own wait stops one draft edited without end from holding back the rest.
Round 2 found the code still decided due per offer and had no cap, so the key reopens as `design`.
The fix changes the due rule and adds a constant, so it needs a fresh review.
