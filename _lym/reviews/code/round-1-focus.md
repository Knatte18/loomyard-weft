---
round: 1
focus:
  - "Hand-over timing (internal/shedadapters/bouncerdecision.go, burlerfix.go, roundcontext.go, and the segment's row order): parentFindings reads a round's fixer-report. Trace when routeDecisions and escalateUndecided run relative to that round's fix, and settle whether a to-parent finding reaches the parent on every path, with EscalateDecisions on and off, and whether a ruling on it can be recorded and is recorded."
  - "Parity with decision-class findings: find every place that keys on ClassDecision or on the decision findings (the refusal check, ledger and BLOCKING handling, accept and auto-accept paths, carry-over and open risks, the in-scope ruling, the CLI verbs and their help text, stencils) and settle for each whether a handed design finding needs the same treatment."
  - "Fix exits and bad input (burlerfix.go, fixerreport.go): settle what happens to a handed finding when the fix ends in gate exhaustion, a retry, a replay or harvest, or when the fixer-report or review does not read or parse, and whether any of these drops it silently or sends it twice."
  - "Conditions for offering to-parent: compare where designHandoffRule is rendered (RunOpts.DecisionsRouted) with where CheckFixerReport admits it and where the routing consumes it, and settle whether the three agree in every row configuration. Also check the rule and the fix-step stencil against each other, including deferred versus to-parent and the re-deferral escalation."
  - "Guard call (internal/hubgeom/hubgeom.go, internal/burlerengine/prompt.go): settle whether every path that builds the fixer's Geometry sets GuardsAccepted as the hub's gate would decide, including the config absent or failing to load, and whether other fixer-facing text still tells a fixer to pass --guards under a scoper that refuses it."
  - "Tests: check that the new and changed tests would fail without the change they cover, in particular the escalation, in-scope and held-finding paths for a handed finding and the GuardsAccepted wiring from hub config to prompt."
---

The answer key is the decision record alone, and only its Goal section has content; there is no plan.
The second change spans the fixer contract, the Bouncer's escalation and the next round's context, so the focus leans there.
