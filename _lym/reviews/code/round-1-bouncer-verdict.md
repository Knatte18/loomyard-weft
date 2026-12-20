---
verdict: CONTINUE
rationale: "Round 1 carries two BLOCKING design findings (F1 TMPDIR outside a run or session directory, F2 lym credentials readable in the restore tent) and three MEDIUM design findings (F3, F4, F5), so the loop has not converged."
---

The latest review carries F1 and F2 at BLOCKING and F3, F4 and F5 at MEDIUM, all class `design`. Each is gating.

F1 cites the Temp root rule of PATTERN-lym-files, and F2 the Credentials rule of PATTERN-tent-exits. Neither is relabelled or downgraded.

No finding is departed from its own class or severity. The review carries no `## Focus departures` section, so there is none to ratify.

F6 is MEDIUM `consistency` and does not gate by itself. It stays open in the ledger.
