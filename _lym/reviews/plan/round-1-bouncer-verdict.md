---
verdict: CONTINUE
rationale: "Round 1 carries gating design findings F1 (BLOCKING, moved tests in card 16 would need lym imports) and F3 (MEDIUM, card 9 routes the release answer through the farm channel). All three focus departures are ratified as honestly reported and their unchecked parts go to the round 2 focus. No finding is relabelled."
---

The decision rule gives `CONTINUE`: the latest round carries one BLOCKING finding (F1) and one design-class finding at MEDIUM (F3).
F1 also cites `PATTERN-network-module`, so it stays gating at its listed severity.
F2, F4, F5, F6 and F7 are not design-class and do not decide the verdict.
No finding's class or severity is relabelled.

Focus departures, each ratified as a truthful account of what was left unchecked, none as settling its question:

- Card 18: ratified. The flow test's assertions were not traced through `forward`, so the question is carried into the round 2 focus.
- Cards 12 and 13: ratified. Card 12's tier0 tests were not read row by row, so the question is carried into the round 2 focus.
- Cards 6, 8, 16 and 17: ratified. Card 17's search was not run, so it is carried into the round 2 focus.
