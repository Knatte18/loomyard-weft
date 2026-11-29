---
verdict: CONTINUE
rationale: "F1 is a MEDIUM design finding on lock-order-flip-deadlock-with-base-binaries, a key open since round 1 and unchanged"
---

The round-2 review carries one finding, F1, at MEDIUM and class `design`.
It carries round 1's F2, which maps to the ledger key `lock-order-flip-deadlock-with-base-binaries`,
and the facts list that key as open in an earlier round.
The review reports it as still open: `pullLocked` and `lockWeftForReplay` still wait without bound on a write lock while holding the push lock,
and the change description's Merge danger section is unchanged.
A gating-class finding at MEDIUM on such a key keeps the loop going.

The review reports the other round-1 findings resolved and raises nothing new.
No finding was relabelled, and the review has no `## Focus departures` section to ratify.
