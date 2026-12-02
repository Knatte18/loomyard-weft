---
round: 2
ledger:
    - key: beam-land-no-agent-session-refusal
      rounds:
        - 1
      status: resolved
    - key: beam-ready-opens-pr-against-github-auth
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: land-beam-awaiting-reopens-closed-episode
      rounds:
        - 1
      status: resolved
    - key: board-run-settings-merge-in-not-reconciled
      rounds:
        - 1
      status: resolved
    - key: template-still-offers-merge-in
      rounds:
        - 1
      status: resolved
    - key: merge-task-mark-untested
      rounds:
        - 1
      status: resolved
    - key: refusal-after-review-wait-untested
      rounds:
        - 1
      status: resolved
    - key: docs-say-beam-lands-with-no-review
      rounds:
        - 1
      status: resolved
    - key: ready-way-forward-omits-merge-into-parent
      rounds:
        - 1
      status: resolved
    - key: wrapped-pr-refusals-omit-ready-again
      rounds:
        - 1
      status: resolved
    - key: ready-changes-closed-pr-before-refusing
      rounds:
        - 1
      status: resolved
    - key: parent-of-chain-merge-mark-mistakes-task-pair
      rounds:
        - 1
      status: resolved
    - key: value-list-literal-in-finalize-pr
      rounds:
        - 1
      status: resolved
    - key: untested-review-path-branches
      rounds:
        - 1
      status: resolved
---
Round 1 raised fourteen findings; round 2 raised one.
Thirteen keys are resolved.
The open key is `beam-ready-opens-pr-against-github-auth`: the code opens and updates a pull request under `lym beam ready`, which is in scope by the parent's ruling, and the fix is to name the verb in the `PATTERN-github-auth` entry.
Round 1 filed it as `decision`; round 2 files it as `design`, which gates.
The fix text states the amended entry, so it is `mechanical`.
