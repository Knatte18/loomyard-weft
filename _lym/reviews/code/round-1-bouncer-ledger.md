---
round: 1
ledger:
  - key: codex-broken-agent-cache-unmarked-refusal
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: grants-comment-gotoolchain-download
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: hub-test-widened-skip-no-trailer
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shuttle-doc-agent-cache-reads-read-only
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the review found that the diff builds every decision of the record and every card of the plan.
It raised four findings, none of them gating.

- `codex-broken-agent-cache-unmarked-refusal`: `readyHome` in `codexengine.go` returns an unmarked error for an agent cache that cannot be resolved, so the run does not halt for the operator.
- `grants-comment-gotoolchain-download`: the agent-cache comment in `grants.yaml` describes a toolchain download that `GOTOOLCHAIN=local` rules out.
- `hub-test-widened-skip-no-trailer`: the hub tests skip on more layers than before, and no `Loosened-Check:` trailer names them.
- `shuttle-doc-agent-cache-reads-read-only`: the "So is" sentence in `shuttleengine/doc.go` reads as if the agent cache were read-only.
