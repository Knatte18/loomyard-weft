```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix's change set against its surroundings and confirm each set-premise finding covers every member of its set (fix-code-consistency lens).

Unchecked sets: none. I reran the searches for F1, F5 and F6. F2's set is the effort-gated emit sites in both engines and their docs, and all of them are in my context.

**Findings**

1. **LOW**: `contracts/stencils/engine/claude/subagent-lookups.md:7` and `contracts/stencils/engine/codex/subagent-lookups.md:7` were not changed, but F6 changed their sibling stencils.
   - **Summary:** these two stencils hand lookups to fresh subagents and tell the writer what to take from the subagent passage. They still list only the effort and leave out the no-`cd` brief.
   - **Evidence:** the claude stencil says "Give each Agent call the `effort` that the subagent passage of your system prompt names." The codex stencil says the same with `reasoning_effort`.
   - **Why it matters:** read-only lookup subagents are the case `_lym/landing/summary.md` names as the original slip ("Read-only subagents still ran `cd` in their first listing call"). F6's premise covers every stencil that lists what a call or prompt takes from the passage, and these two are members the review did not name.

2. **LOW**: `docs/overview.md:870-871` was not changed; it is the Codex twin of the F5 edit at `docs/overview.md:845-846`.
   - **Summary:** the Codex paragraph says what the subagent passage carries (the effort, when `codex.efforts` lists it) but does not say the passage always has each fresh subagent's brief forbid `cd`. After F2 the passage is emitted even with no effort, and this paragraph does not say so.
   - **Evidence:** line 871 says "the subagent passage and `agents.default_subagent_reasoning_effort` carry the effort `agents.efforts` gives the role when `codex.efforts` lists it". Compare the F5 edit at line 846: "it also has each fresh subagent's brief forbid `cd`".

**Checked and clean**
- **F1:** no copy of the rule text and no reference to `SubagentShellDirectoryRule` or `subagentbrief` remains outside `_lym`.
- **F5:** the Claude line at 845-846 is updated.
- **F2:** both manifest comments ("empty when it has none") still hold for the deny notice, so I am not raising them.

Throwaway repositories created: none.

Tool calls:
1. Grepped the repository for leftover rule copies (F1), stencils naming the subagent passage (F6) and docs describing it (F5). My context did not cover files outside the ones the review named.
2. Read the `subagentPassage` comments in `codexengine/manifest.go` and `claudeengine/manifest.go`, and grepped both engines' `doc.go`. My context did not show these sibling comments, and F2 changes what the passage can be.
