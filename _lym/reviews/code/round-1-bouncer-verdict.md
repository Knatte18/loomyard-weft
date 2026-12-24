---
verdict: CONTINUE
rationale: "Round 1 carries two gating design findings at MEDIUM, F1 (two relays to one machine replace each other's links) and F2 (forged announcements crowd out real machines); no BLOCKING finding, no relabel."
---

Round 1 has 13 findings: 0 BLOCKING, 4 MEDIUM, 9 LOW, 0 NIT. The decision rule says `CONTINUE` while a design-class finding stands at MEDIUM or worse, and F1 and F2 do.

- F3 and F4 are MEDIUM `consistency`, so they do not gate. F3 and F11 touch text of `PATTERN` entries, but each reports that the text lags behind the change (the review says of F3 that the code is right), not that the code breaks an entry, so neither is raised to BLOCKING.
- No finding was departed from its class or severity.
- The review has no `## Focus departures` section, so there is nothing to ratify.
- There is no previous ledger.
