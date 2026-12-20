---
round: 1
ledger:
    - key: prime-exclude-assertion-satisfied-by-anchored-lines
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: runflow-fatalf-names-no-step
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: summary-same-machine-claim-unsupported
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: override-flow-comment-overstates-step-setup
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: render-flow-comment-omits-last-step
      rounds:
        - 1
      status: open
      class: consistency
      severity: NIT
      fix: mechanical
---
Round 1 opened five keys.
The one gating key is the prime exclude check in `internal/heddlecli/cli_integration_test.go`: its substring match is satisfied by the `/backend/<path>` lines the reanchored pair leaves in the shared exclude file, so a render that seeds nothing for the prime passes.
The others are a missing step name in `runFlow` failure output, an unsupported same-machine sentence in `_lym/landing/summary.md`, and two inaccurate flow comments.
Each finding's text fixes the result of its correction.
