---
round: 1
focus:
  - "internal/shedadapters BuildRoundContext, the burler fixer prompt and the fix exit: the goal names both review and fix rounds. Settle whether a ruling recorded after a round's review, or between that review and its fix, reaches the agent that acts on the finding."
  - "rulingsSincePreviousSnapshot and recordRoundStart: the window is 'since round N-1 started'. Trace a finding that stays held or in scope over several rounds, a retried or resumed round, and a snapshot with no ruling digests, and settle whether each ruling bearing on an open finding is listed where it is needed."
  - "internal/burlerengine/prompt.go narrowedByRulingMark and the closing 'A ruling wins' line: settle whether the instruction is coherent for the reviewer, given what the round check, the in-scope mark and the held mark accept, including a ruling that leaves nothing to build and a finding that is held but not in scope."
  - "Other consumers of round context or prior findings (other review producers, hardener rounds, parent-review asks, stencils) and other writers of the `## Rulings` section: settle whether any call site that needs the rulings was missed."
  - "The record's Goal also says a ruling's premise was not checked when recorded and offers marking the circling decision at `lym loom decision rule` time: settle what of the Goal the diff covers and whether any part left out is accounted for."
  - "Docs and comments describing the snapshot, the round context and the prior-findings block, plus the new tests: settle whether they match the code, and whether the tests exercise the reported sequence through to the review prompt."
---

Seeded from the decision record's Goal and the single commit in the review range. The record holds only a Goal, with no decisions, plan or rulings.
