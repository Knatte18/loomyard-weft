---
round: 1
focus:
  - "internal/shuttleengine/claudeengine/subagents.go and codexengine/subagents.go: the no-cd sentence is appended inside subagentEffortText / subagentPassage, which return \"\" when agents.yaml names no effort. Settle whether a role with no configured effort (or a Codex session with an empty effort) still gets the no-cd brief, and whether gating the rule on effort is a correct design for the goal of reaching every read-only subagent."
  - "internal/shuttleengine/subagentbrief.go SubagentShellDirectoryRule: the sentence opens with `Its brief` right after a clause about a fork subagent (Claude) or a `fork_turns` fork (Codex). Settle whether `Its` reads as the fork rather than each fresh subagent, and whether the sentence plainly tells the session to put the rule in the brief it writes (the commit message and doc comments say so) rather than describing the brief as already carrying it."
  - "The goal asks to check first whether subagent briefs already carried the no-cd rule (see internal/heddleengine/shipped.json and the standing passages heddle writes, such as the `Keep the shell where it started` passage). Settle whether the diff's own comment claim that a fresh subagent may not receive the session's instruction files holds for each engine, and whether the change duplicates or conflicts with an existing passage."
  - "Doc comments that describe the subagent passage outside the touched lines: claudeengine/doc.go around line 497 (the existing sentence still says the passage names the effort and skills) and codexengine/codexengine.go around line 150. Settle whether each now describes the passage's content consistently with the new sentence."
  - "Tests: subagents_test.go pins the full sentence while codexengine prepare_test.go checks only `never to \\`cd\\``. Settle whether either test also pins the alternatives, whether a test covers the no-effort case where the rule is absent, and whether any golden file (e.g. claudeengine/testdata/settings-golden.json) or other passage test needed updating."
  - "Import direction: claudeengine and codexengine now import the parent package shuttleengine for one constant. Settle whether a shared string belongs in shuttleengine per the repository's package conventions, and whether subagentbrief.go's file and constant comments follow the comment convention."
---

The diff is one commit (cc380ea65) adding a shared no-cd sentence to both engines' subagent passages.
The decision record carries only the goal; scope, decisions and acceptance criteria are empty, so scope is judged against the goal text alone.
