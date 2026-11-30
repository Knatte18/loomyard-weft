---
verdict: CONTINUE
rationale: "Round 2's one finding, F1 (MEDIUM, design) in internal/loomshed/dependencyawait.go#showOverCap, maps to over-cap-stuck-lost-after-mark, a key open in round 1, so the loop has not converged."
---

F1 says a crash between the commit that clears `realign_over_cap` and shed's status write loses the over-cap Stuck.
The review carries it from the round-1 finding on the same defect, so the decision rule requires another round.

The review reports no BLOCKING finding and answers every other round-1 finding as resolved.
No finding was relabelled.
The review has no `## Focus departures` section, so there is nothing to ratify.
F1 cites no PATTERN entry.
