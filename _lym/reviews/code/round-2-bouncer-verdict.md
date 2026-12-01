---
verdict: CONTINUE
rationale: "Round 2 carries BLOCKING F16 (a second exported farm-server start against PATTERN-test-isolation), and design MEDIUM F17 maps to the key test-shared-userns-flag-forces-fallback, open since round 1, so both rules say CONTINUE."
---

F16 is a BLOCKING consistency finding that cites PATTERN-test-isolation's rule that a farm server starts only through `lymbin.StartFarm`; I did not downgrade it.
F17 is class `design` at MEDIUM and carries F4, so I map it to the round-1 key `test-shared-userns-flag-forces-fallback`, which is in the facts' list of keys open in an earlier round, unchanged.
That makes F17 gating as well.
No finding was relabeled.
The review has no focus departures to ratify or reject.
F1 to F3 and F5 to F15 are resolved by the review's prior answers.
