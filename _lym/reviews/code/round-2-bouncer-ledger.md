---
round: 2
ledger:
  - key: tmux-recordings-hand-edited
    rounds: [1]
    status: resolved
  - key: stored-pointer-stale-away-state
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unanswered-slack-message-takes-later-reply
    rounds: [1]
    status: resolved
  - key: away-verb-depends-on-relay
    rounds: [1]
    status: resolved
  - key: unrun-file-length-test-not-named
    rounds: [1]
    status: resolved
  - key: old-slack-message-sets-away-again
    rounds: [1]
    status: resolved
  - key: slash-command-does-not-end-away
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: removed-beam-leaves-away-state
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: mechanical
  - key: slack-stop-help-incomplete
    rounds: [1]
    status: resolved
  - key: blast-radius-too-narrow
    rounds: [1]
    status: resolved
  - key: stale-presence-path-comment
    rounds: [1]
    status: resolved
  - key: waitreminder-case-names-old-presence
    rounds: [1]
    status: resolved
  - key: restart-cap-reordered
    rounds: [1]
    status: resolved
  - key: standin-inventory-names-presence-file
    rounds: [1]
    status: resolved
  - key: hookoutput-doc-too-narrow
    rounds: [1]
    status: resolved
---

Round 1 raised fifteen findings, one of them BLOCKING (hand-edited tmux recordings).
Round 2 reports twelve resolved, none blocking, and three carried.

- The stale away state is fixed for the stored pointer and the mark; the resend of an expired inject still uses the text of the first send. This is the one gating item.
- The slash-command limit is ruled as accepted with no behaviour change, but the texts that ruling asks for are not written.
- The removed-beam leftover is accepted by the arbiter's ruling with no work for the fixer; it stays open only because the decision record has no entry settling it.
