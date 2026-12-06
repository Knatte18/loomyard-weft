---
round: 2
ledger:
  - key: ratcheted-files-grow-no-move
    rounds: [1]
    status: resolved
  - key: deps-notice-labelled-landing
    rounds: [1]
    status: resolved
  - key: run-post-receiver-geometry-failure
    rounds: [1]
    status: resolved
  - key: relay-drop-rests-on-missing-refusals
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: awaitsreply-openquestions-comments-stale
    rounds: [1]
    status: resolved
  - key: holder-settled-notice-wording
    rounds: [1]
    status: resolved
  - key: gateholddeps-doc-old-destination
    rounds: [1]
    status: resolved
  - key: untagged-post-comments-false
    rounds: [1]
    status: resolved
  - key: direct-line-double-route-unstated
    rounds: [1]
    status: resolved
  - key: extends-on-rewritten-list
    rounds: [1]
    status: resolved
  - key: creel-notice-step2-noop
    rounds: [1]
    status: resolved
---

Round 1 raised eleven findings; round 2 resolved ten of them.
The open one is the relay drop condition in card 9 (F12, carrying F4), now LOW `consistency`.
Its fix text names the exact replacement wording, so it is mechanical.
