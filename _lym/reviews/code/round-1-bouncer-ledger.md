---
round: 1
ledger:
  - key: agent-activity-doc-omits-capture-marker
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with no prior ledger.
The review raises one finding: the `agentActivityFor` doc at `internal/loomcli/looparm.go:223` lists a held drift capture lock or compare marker as activity but omits the capture marker that `driftengine.Active` now also probes.
The finding's text gives the exact replacement wording, so the fix is mechanical.
