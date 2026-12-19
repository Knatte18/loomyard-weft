---
verdict: CONTINUE
rationale: "Round 1 carries a BLOCKING design finding (F1: D2's farm fallback rows assert effect order and cannot become a tier0 table) and three MEDIUM design findings (F2, F3, F5); no finding was relabelled and the review has no Focus departures section."
---

Gating findings: F1 (BLOCKING), F2, F3 and F5 (MEDIUM), all of class `design`.

F4 (MEDIUM, `consistency`) and F6 to F9 (LOW) go to the fixer and do not gate on their own.

F10 (LOW) is of class `decision`: the order of this run against `farm-keep-runs-on-septim` goes to the run's parent, not to the fixer.

No finding's class or severity was relabelled. The review has no `## Focus departures` section, so there is none to ratify or reject.
