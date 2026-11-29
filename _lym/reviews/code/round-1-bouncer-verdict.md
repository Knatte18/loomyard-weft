---
verdict: CONTINUE
rationale: "Round 1 carries 2 BLOCKING and 5 MEDIUM design findings (F1-F7), so the loop has not converged; no finding is relabelled."
---

The review holds 11 findings, all class `design`: F1 and F2 BLOCKING, F3 to F7 MEDIUM, F8 to F11 LOW.
No finding's own entry shows a mislabel, so none is departed from.

F2 cites `PATTERN-test-stand-ins`.
It stays BLOCKING and `design`.

Focus departures: the one departure is ratified.
The reviewer did not run the recording command, because running the tier3 test or calling a real repository is forbidden for this task as the review states it,
and settled the question by reading the gate verb's argument handling, the tier3 command and the test's flags.
