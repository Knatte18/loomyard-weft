---
verdict: CONTINUE
rationale: "Round 1 carries BLOCKING finding F1 (scope): the dead-leader prune wait, the Backstop-then-Prune order of step 1b2a at internal/landingshed/finalize.go:571, gets no pure landingshed function with tier0 rows though the board entry's Delivers and Exports name it, and the cut real-git phase leaves the order untested; any BLOCKING finding means CONTINUE. F2, F3 and F4 are LOW consistency and do not gate. No relabels."
---

The latest round has one BLOCKING finding, F1. It is class `scope`, so it is not gating by class, but the decision rule makes any BLOCKING finding mean `CONTINUE`.
F1 cites the board entry's Delivers and Exports, not a `PATTERN.md` entry, so it gets no special weight from a citation. Its BLOCKING severity stays because a BLOCKING finding is never relabelled downward.

F2 (the change description overstates which decisions it carries, and depends on how F1 is settled), F3 (the stale runsHubStartStates doc) and F4 (the pushParent doc comment dropped the no-landing fact) are LOW consistency findings and do not gate.

No finding is relabelled. The review has no `## Focus departures` section, so there are none to ratify or reject.
F1's own fix text says the fixer may find no shape over plain facts that is less contrived than an order list. If so, the remaining route is a parent ruling that accepts the gap, and only `ly:orch` can make that ruling.
