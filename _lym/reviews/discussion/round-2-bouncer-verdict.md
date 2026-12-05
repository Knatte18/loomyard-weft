---
verdict: CONTINUE
rationale: "Round 2 carries BLOCKING F1 (shell guard reads internal/langtable outside PATTERN-leaf-packages' closed import set, with the declared change not in the record) and gating MEDIUM F2, which carries round-1 key d6-exempt-set-misses-kind-packages."
---

F1 is BLOCKING and class `design`, and it cites a listed PATTERN entry, so it stays BLOCKING.
Its key `shellguard-imports-langtable-leaf-pattern` is first raised this round.
A BLOCKING finding blocks convergence whatever its key's history.

F2 is a gating-class MEDIUM mapped to `d6-exempt-set-misses-kind-packages`, open in round 1 and reopened unchanged in substance.
That alone also blocks convergence.

No finding is relabelled and the review has no `## Focus departures` section.
Round-1 keys the review marks resolved (F1-F3, F5-F14 by its prior list) are carried as resolved in the ledger.
