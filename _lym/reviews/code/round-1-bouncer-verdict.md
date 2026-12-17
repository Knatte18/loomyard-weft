---
verdict: CONTINUE
rationale: "F1 is a design-class MEDIUM finding (a sandbox child ended by the daemon's stop is reported as a failed start that says re-run, at internal/sandboxhub/runner.go#Run), so round 1 carries a gating finding"
---

F1 gates the round under the decision rule.
F2 (consistency, MEDIUM) and F3 (design, LOW) do not gate, though both are still to be fixed.

No class or severity is relabelled.
The review has no `## Focus departures` section, so there is nothing to ratify.
No finding cites a PATTERN entry.
