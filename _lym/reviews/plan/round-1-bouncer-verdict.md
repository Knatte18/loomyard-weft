---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING findings (F1, stand-ins of lymnet/farmserve; F2, no card records the --ssh port as SSHPort) and two design findings at MEDIUM (F3, F4), so the loop has not converged"
---

The latest round holds 9 findings: 2 BLOCKING, 2 MEDIUM and 5 LOW.

- F1 (BLOCKING, design) cites `PATTERN-test-stand-ins`, so it keeps its severity.
- F2 (BLOCKING, consistency) gates on its severity.
- F3 and F4 (MEDIUM, design) gate on their class and severity.

I relabelled no finding. The review carries no `## Focus departures` section, so there is none to ratify or reject.
