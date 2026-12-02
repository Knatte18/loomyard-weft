---
verdict: CONTINUE
rationale: "Round 2 carries two BLOCKING design findings, F1 (dobbyengine stall harness still fakes DeclaredWait, VerifyMarker, TimingMedians and RowPhase) and F2 (TestVerifyRunning writes verifytree's marker as raw YAML), both on keys open since round 1; F3 (LOW) is the open remainder of round 1's F9."
---

The decision rule continues while the latest round carries any BLOCKING finding.
Round 2 has two, F1 and F2, and both map to ledger keys already open in round 1, so neither counts as newly raised.

No finding is relabelled, and the review has no `## Focus departures` section to ratify or reject.

Eight of round 1's findings are resolved: F3, F4, F5, F6, F7, F8, F10 and F11.
The review says F9 is half fixed, and the open remainder is F3 of this round.
