---
verdict: CONTINUE
rationale: "Round 1 carries a BLOCKING design finding (F1, a ref or config read after a release decodes the pack index again and arms no release) and a MEDIUM design finding (F4, SIGUSR1 heap reports outlive their swept traces)"
---

No class or severity was relabelled, and the review carries no `## Focus departures` section.

F1 and F4 each keep the loop open under the decision rule.
F2, F3 and F5 to F8 do not gate by class or severity, but are still to be fixed.
