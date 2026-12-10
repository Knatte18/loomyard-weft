---
verdict: CONTINUE
rationale: "Round 1 carries F1, a BLOCKING finding that cites PATTERN-research-preamble (gating, not downgraded), and F2, a MEDIUM design finding that cites PATTERN-test-speed; either alone means CONTINUE. No relabels were made."
---

Round 1 is the first round, so there is no prior ledger to carry forward.

- **F1** (BLOCKING, consistency): the study's acted-on outcome in the report preamble and in the README index entry has no landing slug, which the index's field definition requires and `PATTERN-research-preamble` makes binding. It cites a listed PATTERN entry, so it is gating and stays BLOCKING.
- **F2** (MEDIUM, design): the tier-timeout row's unit drops from 3 s to 1 s, so the timeout can kill the stand-in before it records. It cites `PATTERN-test-speed`. This is a gating class at MEDIUM.
- **F3** (MEDIUM, decision): the 20 s aim is not shown met. The parent decides this. It is not a gating class.
- **F4** (NIT, design) and **F5** (NIT, consistency): these are comment and heading fixes. Neither gates.

The review has no `## Focus departures` section, so there is nothing to ratify. Recent commits on the branch say they fix F1, F2, F4 and F5. Under the prompt's rules those fixes are new text that no fresh reviewer has seen, so they do not count as convergence. Round 2 must review them.

The `## Rejected` entry, code-scope's LOW finding about the 1 s row kept at `scopes_integration_test.go:908`, comes from the review's own reasoning. Nothing here reopens it.
