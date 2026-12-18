---
verdict: CONTINUE
rationale: "Round 1 carries gating design findings: F1 (BLOCKING) and F2, F3, F4 (MEDIUM), each a git mutation the audit now leaves unread"
---

This is the first round, so there is no prior ledger.
The review reports four gating findings, all of class `design`.

- F1 (BLOCKING): a shell outside the line that opens the here-document runs a body the audit skips.
- F2 (MEDIUM): command substitutions in a body with an unquoted delimiter go unread.
- F3 (MEDIUM): a misread delimiter makes the audit skip the rest of the command.
- F4 (MEDIUM): commands that run stdin as shell code are missing from the recognised set.

F5 and F6 (LOW, `consistency`) do not gate.
No finding was relabelled, and none cites a PATTERN entry.
The review has no `## Focus departures` section.
