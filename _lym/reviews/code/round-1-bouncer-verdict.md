---
verdict: CONTINUE
rationale: "Round 1 carries gating design findings: F1 BLOCKING (the in-process loop's kill-on-close job ends the driver on Windows), F4 and F5 MEDIUM; no finding was relabelled"
---

Round 1 has 8 findings: 1 BLOCKING, 4 MEDIUM and 3 LOW.
Three of them gate: F1, F4 and F5, all of class `design`.
F6 is also `design`, but LOW, so it does not gate.
This is the first round, so there is no earlier ledger and no recurring key.
No finding cites a `PATTERN` entry.

Focus departures:

- Drive tests in tier1 and tier2 not read: rejected.
  The departure leaves open whether tests that now take the in-process path still check what their names say, so the next round's focus asks for it.
- No separate reading of the waiter beat for a settling driver: ratified.
  The review states that a settling driver writes no beat between loops, as before the change.
