---
round: 1
ledger:
  - key: resume-doc-overstates-no-clear-on-bolt-hold-refusal
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 raised one finding (F1 in that review).
The doc comment of `Resume` in `internal/tenderengine/resume.go` says a bolt-hold slug is refused with nothing lifted or cleared, but the in-lock refusal runs after `req.Clear`.
The review gives the replacement comment text and asks for no code change.
