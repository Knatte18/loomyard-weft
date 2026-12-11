```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check through the fix-code-correctness lens the F1 edits to `docs/research/run-time-savings-study.md` and `docs/research/README.md`.

The change set is prose only. It has no function, branch, signature or test, so there is nothing to run and no caller to break.

**Finding 1 — LOW — `docs/research/README.md:524`, the new text "of 67 round-1 continues of every kind, 64 answered a decision-class escalation and 3 were budget continues over open BLOCKING entries, and in 16 of the 31 runs…"**
- The edit leaves the index sentence ungrammatical. The line now reads "since the Bouncer … escalates, of 67 round-1 continues of every kind, 64 answered…, and in 16 of the 31 runs… it was a defect…".
- The old text was a parallel list of "since" clauses, so each item ran on from "since".
- The new "of 67 … 64 answered" fragment has no subject and breaks that parallel.
- A reader will notice, though the figures are still right.
- A fix: "since the Bouncer … escalates, 64 of the 67 round-1 continues, of every kind, answered a decision-class escalation while 3 were budget continues over open BLOCKING entries, and in 16 of the 31 runs… ". The clause can also be split with a semicolon.

The study preamble at `run-time-savings-study.md:11-12` reads correctly. The figures match the review: 64 and 67 are kept, and the 3 budget continues match `_lym/landing/summary.md`. The line lengths are under the limit.

No tool calls made. No throwaway repository created.
