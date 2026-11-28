---
verdict: CONTINUE
rationale: "Round 1 carries BLOCKING findings F1, F2, F3, F4 and gating-class MEDIUM findings F5, F6, F10; F7 is raised from MEDIUM to BLOCKING because it cites a PATTERN-code-conventions violation"
---

The decision rule requires `CONTINUE`: the latest round carries BLOCKING findings and design-class findings at MEDIUM or worse.

- **BLOCKING:** F1 (a failed read of origin's tags reads as nothing owed), F2 (non-transport read failures have no mapping to today's archive error),
  F3 (the archive tag would sit on the pre-commit tip) and F4 (rules are asked to fill result fields that nothing carries).
- **Gating-class at MEDIUM:** F5, F6 and F10.
- **Departure:** F7 is raised from MEDIUM to BLOCKING, class unchanged.
  Its own entry cites a violation of `PATTERN-code-conventions` (repeated literals), and such a finding is gating and held at BLOCKING under the constraints.
  No other finding is relabelled.

The review has no `## Focus departures` section, so there is none to ratify.
No `PATTERN` entry conflicts with the rest of the judge's instructions.
