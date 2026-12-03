---
verdict: CONTINUE
rationale: "Round 1 carries BLOCKING findings F1 (sshd stays on port 22 under socket activation), F2 (start script run outside lymbin.StartFarm, PATTERN-test-isolation) and F7 (relabelled MEDIUM to BLOCKING, PATTERN-child-processes), plus gating design findings at MEDIUM F3, F4, F5 and F6."
---

The latest round meets both `CONTINUE` conditions: it holds BLOCKING findings and `design` findings at MEDIUM.

F7 is relabelled from MEDIUM to BLOCKING.
Its review entry cites a violation of `PATTERN-child-processes`, and the entry's background does ask a path to log the teardown wherever it waits on a process.
The constraints rule that a finding citing a listed entry is never below BLOCKING wins over the review's MEDIUM label.
No other finding is relabelled, and no class is changed.

The review has no `## Focus departures` section, so there is none to ratify or reject.
