---
verdict: CONTINUE
rationale: "Round 1 carries five gating design findings: F1 (BLOCKING, a none tier runs nothing under --card for a symbol of another language) and F2, F3, F4 and F6 (all MEDIUM)."
---

The latest review has 12 findings: 1 BLOCKING, 7 MEDIUM and 4 LOW.

The gating-class findings at MEDIUM or worse are:

- F1 (BLOCKING): under `--card`, a tier of a row with no source extension can run nothing.
- F2 (MEDIUM): `input_paths` is not applied to a card target that names a symbol.
- F3 (MEDIUM): an extensionless file is seeded as a symbol of the plan's language.
- F4 (MEDIUM): `covers` can drop a tier that counts another language's tests.
- F6 (MEDIUM): the test over every row does not assert what a tier runs for its own language's file.

No finding was relabelled. The review has no `## Focus departures` section, so there is no departure to ratify.

F5 is class `decision` and does not gate by itself. It asks the operator or the run's parent to choose how `diff_only` and `low_paths` narrowing behaves at landing.
