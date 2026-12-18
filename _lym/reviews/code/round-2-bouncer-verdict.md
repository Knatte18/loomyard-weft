---
verdict: CONTINUE
rationale: "The round 2 review carries one BLOCKING finding, F9: the quoted after-run figures were measured on tree 9c7c8085e, before commit 4efe57576 changed what the tests run. The eight keys open in round 1 are reported resolved."
---

F9 is BLOCKING and class `decision`. It is not relabelled, and no other finding departed from its own class or severity.
It cites the decision record's entry 'After run moves to the final tree', not a `PATTERN.md` entry.
The review has no `## Focus departures` section.

F9 needs the run's parent: the review says the record allows no further after run, so the fixer cannot re-measure alone.
The parent either allows one more after run on the final tree, or accepts the 9c7c8085e figures with the three places reworded to say so.
