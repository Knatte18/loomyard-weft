---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/command.go: does CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL on the launch, resume and open lines always equal the value CLAUDE_CODE_PROMPT_CACHE_TTL gets for the same role (claude.prompt_cache_ttl_roles, else claude.prompt_cache_ttl), and is the removed constant gone with no stale reference left?"
  - "internal/shuttleengine/claudeengine/subagents.go and the append-system-prompt path: is the gate-rule passage kept out of forks only for roles whose lifetime is short, and does a one-hour role such as webster or orch keep its prior behaviour?"
  - "Report section 4 names weaver, code-burler-review, code-burler-fix and darn's subagents: does the diff keep the gate call out of each one's forks, including the stencil and spec.go change for darn, with no role left that runs a gate in a short-lifetime fork?"
  - "claude.keep_warm_cap: the decision asks to check it against each role's lifetime; does the diff check it and leave template.yaml and its comment consistent with the roles' lifetimes?"
  - "doc.go, the comments on subagentPromptCacheTTLEnvKey and the removed constant, and the template.yaml comment: do they match the new behaviour, and does any quoted figure still describe a case the diff changed?"
  - "Report.md and docs/research/README.md: is the study marked acted-on in both, and do the commit messages' claims of savings or agreement carry before and after figures where they make such claims?"
  - "Tests (command_test.go, prepare_test.go, settings_test.go, subagents_test.go, spec_test.go): are any assertions loosened against the review base, any duplicated, or any asserting static prose, per the test-economy rule?"
---

Seed focus from the decision record's change list and the diff stat.
The record's other sections are empty, so the Goal entry is the measuring stick.
