---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING findings (F1, a relaunch drops the tented session's links before any repair; F2, new tests skip on Windows against PATTERN-test-speed) and gating design findings at MEDIUM (F3, F4, F5, F6); no finding is relabeled, and both focus departures are ratified."
---

Round 1 has 12 findings: 2 BLOCKING, 5 MEDIUM, 4 LOW and 1 NIT.
The decision rule says `CONTINUE` on either BLOCKING finding alone, and F3 to F6 are also design-class at MEDIUM.
F7 is MEDIUM but scope-class, so it does not gate by itself.
It stays open and is still to be fixed.

No finding's class or severity is changed.
F2 is already BLOCKING and stays so.

## Focus departures

- Test coverage of the changed paths: ratified.
  The review reports that the start test reaches `FindRun` and the end test drives the real `finalize` and `stopRecorded`.
  The uncovered relaunch path is filed as F1, whose fix asks for a test row, so no separate test finding is needed.
  The restart-into-tenter check still has no row, as the review states.
- Board entry read from the decision record's `## Goal` after `lym board get` refused: ratified.
  The record is the answer key the rubric names.
