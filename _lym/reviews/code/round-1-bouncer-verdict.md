---
verdict: CONTINUE
rationale: "Round 1 carries two gating design findings at MEDIUM, F1 (arm.js takes a Konsole window activated before windowAdded as the focus holder) and F3 (no test drives ClientPIDs against a real tmux); the fixes made since are new text no fresh reviewer has seen, so they do not count as convergence."
---

Round 1 raised four findings: F1, F3 and F4 of class `design`, F2 of class `consistency`.
F1 and F3 are `design` at MEDIUM, so each is gating and the decision rule gives `CONTINUE`.
F2 is MEDIUM `consistency` and F4 is LOW `design`; neither gates.
No finding is relabelled.
The review carries no `## Focus departures` section, so there is nothing to ratify or reject.
The fixer's commits for F1 through F4 are on the branch, but in round 1 a fix never counts as convergence;
round 2 reviews them fresh.
