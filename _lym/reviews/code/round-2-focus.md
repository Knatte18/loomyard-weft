---
round: 2
focus:
  - "Where heddle writes the board-policy skill (`internal/heddleengine/target.go` BoardPolicySkillFile) and where Codex reads project skills (`internal/shuttleengine/codexengine/skillload.go` projectSkillPath), does the `.claude/skills` folder name come from one declaration, or is it still declared in more than one place?"
  - "In `internal/shuttleengine/claudeengine/scope.go` resolveSessionScope, is the `board-policy` project skill hidden in a session that does not preload it, or does every role now list it?"
  - "In `internal/fabricengine/reinterpret.go` AddTemplateExcludePaths, does a fabric.yaml whose `warp_exclude:` is empty or `~` come out as a file fabric's strict load accepts?"
  - "Does `internal/fabricengine/reinterpret_test.go` TestAddTemplateExcludePaths show that the rewrite keeps a hub fabric.yaml's other keys and comments?"
---

Focus targets the findings the fixer touches in round 1.
