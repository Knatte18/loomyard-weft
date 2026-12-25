---
round: 1
ledger:
  - key: handover-fails-call-after-fast-listener-restart
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: pass-over-line-names-peer-run-stays-with
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: stopped-earlier-fixer-changes-unreported
    rounds: [1]
    status: open
    class: scope
    severity: LOW
    fix: mechanical
  - key: sleepslack-comment-false-reason
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: farmdoc-damaged-cache-reads-as-code-failure
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: gate-farm-doc-another-host-without-limit
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: toolchaincrash-doc-misses-repeated-crash
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: enotdir-path-loses-changed-files-list
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
---

Round 1 raised eight findings, with no BLOCKING one.
The single gating one is the hand-over path: a peer whose draining listener withdrew a lease is kept as a candidate only while it still reads as pending, so a fast restart fails a farm-only call with one peer.
The others are one narrower reporting line, one unreported set of fixer edits, one error case in the changed-files digest, and four comment or document statements.
