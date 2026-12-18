---
round: 1
ledger:
    - key: research-preamble-and-index-not-updated
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
    - key: sandbox-hubs-template-comment-omits-orch-defer
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: permits-maywrite-comments-not-self-contained
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: admitted-only-sentences-contradict-orch-admission
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
    - key: orch-request-without-sandbox-field-wrong-refusal-rule
      rounds:
        - 1
      status: open
      class: design
      severity: NIT
      fix: mechanical
---
Round 1 is the first round, so no key carries over.
The open blocking item is the study `docs/research/area-trial-sandboxes-round-3.md` and its entry in `docs/research/README.md`, neither yet recording that the drift-defer finding was acted on.
The rest are local wording corrections in comments and docs, and one refusal-rule edge in the strand broker reachable only by a malformed request.
The review found no problem with the admission's role matching, hub reach or tests.
