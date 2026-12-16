---
verdict: CONTINUE
rationale: "Round 2 carries four BLOCKING design findings (F19 hub facts stand-in, F20 revoked peer's open remote forward, F21 2222 default moving sshd off port 22, F22 test-support package vs the os/exec ban); no finding relabelled, no focus departures to ratify"
---

The latest round has 4 BLOCKING, 2 MEDIUM and 1 LOW findings, so the loop has not converged.

- **BLOCKING:** F19, F20, F21 and F22. F19 and F22 cite PATTERN entries this task declares changes to (`PATTERN-test-stand-ins`, `PATTERN-test-isolation`) and stay BLOCKING.
- **Carried from round 1:** F23 (parked ports on an older root step) and F24 (tool facts left for later) stay open at MEDIUM, design. F25 (expiry of a marked key) stays open at LOW.
- **Resolved:** the other fifteen round-1 keys, as the review's `prior:` list records them. For F14 and F15 the review notes that the record's Scope and Open risks edits are still to be applied.
- **Relabels:** none.
- **Focus departures:** the review carries no `## Focus departures` section.
