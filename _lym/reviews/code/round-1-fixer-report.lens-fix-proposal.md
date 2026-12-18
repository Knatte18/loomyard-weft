```yaml
lens: fix-proposal
outcome: reported
```

**Task:** I challenged the proposals carried out as written (F1, F3, F4, F5, F6) for cases where they are wrong or break something else.

**Finding 1 — MEDIUM**
- **Changed text:** the `PATTERN-test-speed` entry in `PATTERN.md`, restored to its merge-base text (F5).
- **Summary:** the change description now claims something the tree no longer holds.
- **Evidence:** `_lym/landing/summary.md:24` says "The `costkit`, `testcost` and `testkit` docs, and the test-speed pattern and its `PATTERN.md` entry, now name the two kits and what stays uncounted." After F5's fallback, the `PATTERN.md` entry names neither `execkit` nor `pollkit`.
- **Proposed change:** drop "and its `PATTERN.md` entry" from that sentence, then run `lym loom validate-description`.

F1, F3, F4 and F6: I built no breaking case. For F4, the external `proc_test` files use no `exec.Command`, so limiting the exception to the in-package tests is right.

No throwaway repositories created.

Tool calls:
1. Read the package clauses and `exec.Command` users in `internal/proc/*_test.go`, plus the `execkit` handling in `internal/testcover/spawnscan.go`. My context lacked the clauses and the scan code, which F4's and F3's wording rest on.
2. Searched `_lym/landing/summary.md` and the `PATTERN-test-isolation` entry in `PATTERN.md`. My context had not shown the change description, which F5's removal could make stale.
