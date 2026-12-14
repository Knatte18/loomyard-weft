---
round: 2
focus:
  - "In internal/burlerengine/prompt.go, read the closing line of priorFindingsBlock and the narrowedByRulingMark text against roundCheck.priorEntry and carriedFinding in internal/burlerengine/roundcheck.go. For each kind of prior finding (held and not ruled in scope, ruled in scope, narrowed by a later ruling), does every move the rendered text invites pass the round check, and does a test pin it?"
  - "Compare the rules for the prior findings in contracts/stencils/burler/burler-step-review.md with the marks and closing line that priorFindingsBlock in internal/burlerengine/prompt.go renders into the same prompt. Do they give one consistent rule for when to resolve, narrow or carry a finding under a ruling?"
  - "When the reviewer narrows or resolves a prior finding on a ruling, per narrowedByRulingMark in internal/burlerengine/prompt.go, is the ruling's premise checked against the code by anyone? Read this against the mistaken-ruling rule in contracts/stencils/burler/burler-step-fix.md and the Design decisions section of _lym/landing/summary.md."
  - "For a ruling recorded with `lym loom decision rule` while a round's review or fix is running, does that round's fixer learn of it? Look at decisionRuleVerb in internal/loomcli/ruling.go, notifyLiveRuns in internal/loomcli/decision.go, the parent ruling rule in contracts/stencils/burler/burler-step-fix.md, and what _lym/landing/summary.md claims about how the fixer gets a ruling."
  - "rulingsSincePreviousSnapshot in internal/shedadapters lists every ruling recorded since the previous round started. Can a ruling recorded before the parent's later in-scope continue be presented, by the mark or closing line in internal/burlerengine/prompt.go, as overriding that later call?"
---
