---
verdict: CONVERGED
rationale: "Round 2 has no BLOCKING finding and no gating-class finding at MEDIUM or worse: F1 is decision MEDIUM, F3 is consistency MEDIUM, and the only design finding, F2, is LOW; no relabel."
---

The latest round carries three findings: F1 (decision, MEDIUM), F2 (design, LOW) and F3 (consistency, MEDIUM).
None is BLOCKING.
F2 is the only gating-class finding. It maps to `refat-folds-every-git-error-to-absent`, which was open in round 1, but at LOW it does not block.
No finding was relabelled, and the review has no `## Focus departures` section.

These stay open in the ledger, and convergence does not settle them:

- F1: the latest tier1 `git_calls` for `internal/fabricengine` is 5,404 against a bar of 4,209. The parent's ruling accepts about 5,400, but no added entry records it. The parent still has to settle the held finding.
- F2: the `tip` and `commitFileAt` helpers no longer fail on an absent ref.
- F3: the change description's before figures are tier2 baselines labelled tier1.

The review also lists defects it did not raise as findings, under `## Not raised this round`, for the parent to file as notes.
One of them is a difference in answers: for a nested tag, the in-process `ForEachRef` reports a different peeled type from git.
