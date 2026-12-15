---
verdict: CONTINUE
rationale: "Round 3 carries two BLOCKING design findings, F7 (permitlisten localhost vs the sender's 127.0.0.1 forward) and F8 (the farm user cannot read the D1 record, and the policy file lacks the port and kept-off facts); BLOCKING means CONTINUE, and both are keys first raised this round, so not CIRCLING."
---

Both findings are `design` class and BLOCKING, so the round is not converged. I relabeled no finding.

- F7 maps to the new key `permitlisten-host-mismatch-sender-forward`. No earlier ledger has it.
- F8 maps to the new key `policy-file-lacks-port-and-kept-off-facts`. It touches the kept-off rows that D7 reads. That is a different fault from the earlier `keep-off-run-wait-or-fail`, which the review calls resolved in its focus 5 rejection except for F8.
- `keep-off-run-wait-or-fail` is resolved. The review rejects focus 5 apart from F8.
- Prior F1 to F6 are all resolved by the review's own `prior` answers.
- The review has no `## Focus departures` section, so there is nothing to ratify or reject.
- No declared PATTERN entry is cited by either finding.
