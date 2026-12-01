---
verdict: CONTINUE
rationale: "Round 1 carries BLOCKING design finding F1 (engine tests deleted whose behaviour no core row decides) and MEDIUM design finding F2 (PrimeCodeRefusalStands reads the branch for owed-only records), so the loop has not converged."
---

The decision rule gives `CONTINUE` for any BLOCKING finding and for a gating-class (`design`) finding at MEDIUM or worse.
F1 is BLOCKING and class `design`; F2 is MEDIUM and class `design`.
Neither was relabeled, and no finding departs from its review label.

F3 is class `decision` at MEDIUM and so non-gating by class; it is the parent's call and is carried open in the ledger.

Focus departure ratified: the review declined to measure the exact `builderCallCap` count and settled only that lowering it from 2035 to 1984 tightens the check.
That holds, since F1's fix raises the cap again and names the test that prints the new total.
