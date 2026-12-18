---
verdict: CONTINUE
rationale: "Round 1 carries one BLOCKING design finding, F1: template copies taken after boardkit.InstallReplay, against the PATTERN-test-isolation clause that a test installing a process-global seam takes its copies first."
---

F1 is gating and keeps its class and severity.
The clause it cites is in `pattern/PATTERN-test-isolation.md` as the review quotes it: "A test that installs a process-global seam takes its copies before installing it."
The review reports that today's templates come out the same either way, which does not lower a finding that cites a listed entry.

F2 and F3 are LOW consistency findings, stale file headers, and do not gate.
No finding was relabelled, and the review has no `## Focus departures` section.
