---
round: 1
focus:
  - "Which paths that run a verify or red-first command under gate_host farm reach the new wait in internal/verifytree? Settle it for both rows the goal names (Darn-Write, Code-Burler-Fix) and for every other caller of NewVerifyGate, NewRedFirstGate and Verify, including the run of failed tests alone, the gatefixer passes and the guards gate."
  - "What else runs while Verify pauses inside internal/verifytree/farmwait.go and the loop in verify.go? Settle how the pause meets a pause hold, a gate slot, cancellation under context.Background, a driver restart, the running marker and its readers, the budget clock and every timer or stall detector that watches the run."
  - "Does GateResult.Waited reach run.deadline from every closure that can wait? Trace wrapped and composed closures (internal/gatefixer/rowgate.go, internal/shedadapters, red-first Gate and Final), the error returns, and any other reader of elapsed run time."
  - "Is the wait's bound the one docs/gate-farm.md, the doc comments and the unjudged-stop text claim? Settle what 'four hours in all' is counted over when one row calls its closure several times or has more than one waiting gate, and whether the reported waited duration matches."
  - "Does each halt reason now carry whole budget findings and exactly one way forward? Check internal/gatecli/failurereport.go, the gateFailedReason cut in internal/shedadapters/gateattempts.go against every kind of GateOutcome.Reason and each of its consumers, and the wayForwardLead match in internal/loomshed/darnwrite.go."
  - "Do the changed integration tests in internal/loomshed still check what they said before, and do the new behaviours (pause growth, limit spent, deadline moved, status note) each have a test that fails without the change?"
---

Seeded from the decision record's goal (#555, #562) and the two commits in the range. The entries name where to look; none of them states a finding.
