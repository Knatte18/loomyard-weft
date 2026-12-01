---
verdict: CIRCLING
rationale: "F3 (BLOCKING, design) sits on d1-line-targets-unreachable-by-own-sizing, open in rounds 2 and 3 and still open in round 4, so a gating finding on an earlier-round key persists and the fixer deferred the change again."
---

F3 is the only finding in round 4, and it carries F2 from round 3 unchanged: D1 names no per-file table of `internal/fabricengine`, and the support log's measured floor of about 18,260 engine lines stays above the 17,500 bar.
The facts list the key as open in rounds 2 and 3.
The round 3 fixer touched only the support log and left the decision record's D1 rationale, Open risks and Notes as they were, so no progress on the key shows between rounds.
No finding is relabelled, and no Focus departures section exists in the review.

The review's two choices both need a decision about which bar or which kept behaviour gives way.
The ledger marks the finding `design-wrong`, so its fix needs a fresh review.
