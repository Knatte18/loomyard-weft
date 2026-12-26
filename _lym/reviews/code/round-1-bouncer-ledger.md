---
round: 1
ledger:
  - key: wakeups-fixed-interval-list-incomplete
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: reed-display-only-option-list-claimed-complete
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: peer-join-wsl-listen-address-missing
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: peer-join-stale-status-dials-ssh-peers
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: config-layers-direct-read-cases-incomplete
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: child-processes-executable-caller-testtiming
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: leaf-packages-intro-allowlist-buildinfo
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: modelpin-comment-retired-llm-tag
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings and no BLOCKING one.
The common thread is pattern text that the code does not bear out, mostly where a sentence claims to be exhaustive.
The review found nothing out of scope.
It left one point unverified: whether any other direct layer-file read hands on a value, since `internal/dobbyengine/reinterpret.go` and `internal/driftengine/askparentcarry.go` were read only in part.
