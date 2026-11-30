---
round: 1
focus:
  - "Base revision: trace `before.taskBase` into `fz.mergeInBase` (internal/landingshed/finalize.go). Settle whether the diff from it holds the run's change and what landed on the parent since the run forked, as the amended entry asks, when an earlier step (Parent-Align, a previous Finalize pass, a retry after the parent moved) already merged parent commits into the task."
  - "Path selection across passes and restarts: in `gateAndFix` and `mergeParent`, settle which gate form runs after a failed or interrupted narrowed gate, a flaky rerun, a fixer commit, a second merge-in in the same process, and a resumed process whose merge-in is already up to date. Can any of these let a merged tree land with less checked than the answer key allows?"
  - "`tier0BaseScope` (internal/gatecli/scope.go) against the other scope forms: settle how it treats `covers`, `carry: false` and manual tiers, `all_targets`, vet runs, the guard step and its directory, held and watched tests, and the inert-only case, including how `allScope`'s inert check combines with `allInertSince` over the new base."
  - "Records of a narrowed run: it reports scope form `base` while its other tiers run whole. Settle how whole-green records, carry, the verified-tree record and later computed scopes read such a run, so that a narrowed tier0 is never taken as a whole pass and a whole tier1 or tier2 is not mishandled."
  - "Call construction: check every command `gateCall` can append `--tier0-base` to, including a darn Finalize's call over touched trees' targets and any call already carrying targets, `--` or several commands. Check also that `passedByAnotherCall`'s new prefix test excludes exactly the calls its doc comment names."
  - "Test coverage of the new behaviour: settle whether the derivation fallback, the inert-only share, a non-go scoper, a key whose kept tiers hold no tier0, and the base Finalize reads after a real earlier merge are covered, judged under the rubric's test economy rules."
  - "Prose against code: check the claims in `_lym/landing/summary.md`, the commit messages, internal/gateslot/template.yaml, the doc.go files and the pattern/ edits against what the code does, notably the 'fork point' wording and the retry statement. Check the summary carries what the parent's `Added after Discussion` entry requires it to state, and judge the `## Merge danger` door and blast radius."
---

Seeded from the decision record (board entry plus one parent amendment), the change description and a read of the range diff.
No finding has been verified; each entry is a question for round 1 to settle.
