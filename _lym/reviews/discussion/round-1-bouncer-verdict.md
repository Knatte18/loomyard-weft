---
verdict: CONTINUE
rationale: "Round 1 has 3 BLOCKING findings (F1, F2, F3) and design findings at MEDIUM (F4-F17); no finding was relabelled and the review declares no focus departures."
---

The rule asks for `CONTINUE` while the latest round carries a BLOCKING finding or a `design` finding at MEDIUM or worse.
This round carries both: 3 BLOCKING findings and 14 design findings at MEDIUM, 17 gating in all.

- **BLOCKING:** F1 (an unproven key or name can take over a known peer), F2 (the signing machine's peer service never moves to the new build), F3 (the farm's swap back has no release to put back).
- **MEDIUM design:** F4 to F17.
- **For the run's parent, not the fixer:** F18 is class `decision`. It asks whether `machine-start-fa-followup-a9db22` is dropped or runs first, and whether the split tasks depend on `farm-faults-are-infra-faults`.
- **F26 and the declared PATTERN text:** F26 says the new text of `PATTERN-peer-join` drops the farm-key rule. The declared text this round was given already reads "farm keys only via `AuthorizedKeysCommand`". The finding stays LOW `consistency`, and the fixer should compare the record's text with that before changing it. F26 does not gate.

No severity or class was relabelled.
The review has no `## Focus departures` section, so there is none to ratify.
