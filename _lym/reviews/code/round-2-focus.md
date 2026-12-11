---
round: 2
focus:
  - "Where does the text of the no-cd rule given to subagents come from, in internal/shuttleengine, its claudeengine and codexengine packages, and internal/heddleengine (shipped.json entry lym-shell-directory)? Settle whether it stands in one place, as PATTERN-heddle-instructions and internal/heddleengine/placement-rules.md section 3 require."
  - "In claudeengine/subagents.go (subagentPassage, subagentEffortText) and codexengine/subagents.go (subagentEffort, subagentPassage), does every session that can spawn a fresh subagent get the no-cd brief, including with no agents effort, an effort codex.efforts does not list, and any TTL? Check that the doc comments, claudeengine/doc.go, the Prepare doc in codexengine/codexengine.go and the tests in claudeengine/subagents_test.go and codexengine/prepare_test.go agree with the behaviour."
  - "Read the composed subagent passage as the session receives it, on both engines: is it clear that the session is to write the no-cd rule into each fresh subagent's brief, and not into a fork's?"
  - "Do docs/overview.md (the appended-prompt description), contracts/stencils/engine/claude/darn-subagents.md, contracts/stencils/engine/codex/darn-subagents.md and contracts/stencils/engine/claude/assist-fan.md describe what is taken from the subagent passage consistently with what the passage holds?"
  - "The goal asks to check first whether subagents' briefs already carried the rule. Does _lym/landing/summary.md claim only what was checked, per engine (CLAUDE.local.md for a Claude Agent-tool subagent, AGENTS.override.md for a Codex spawn_agent child)?"
---
