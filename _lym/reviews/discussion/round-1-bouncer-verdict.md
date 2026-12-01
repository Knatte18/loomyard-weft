---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING design findings (F1 unfolded per-hub registration entry, F2 D4 way forward failing on a one-key machine file) and six MEDIUM gating design findings (F3, F4, F5, F6, F7, F8); no finding was relabeled."
---

The decision rule says `CONTINUE` while the latest round carries any BLOCKING finding or a gating-class (`design`) finding at MEDIUM or worse.

- BLOCKING: F1 and F2, both `design`.
- MEDIUM `design`: F3, F4, F5, F6, F7, F8.
- Non-gating: F9 (MEDIUM, `consistency`), F10 to F15 (LOW, `design`), F16 (LOW, `decision`, goes to the run's parent), F17 (NIT, `consistency`).

No finding's own review entry shows a mislabel, so no class or severity was relabeled, and the review has no `## Focus departures` section to ratify or reject.
No declared PATTERN change is cited by a finding.
F2 cites `PATTERN-refusal-way-forward` (the refusal's named way forward fails), which supports its BLOCKING weight.

F16 is a `decision` finding: it goes to the run's parent and never to the fixer.
This is round 1, so no earlier ledger exists and no fix can count as convergence yet.
