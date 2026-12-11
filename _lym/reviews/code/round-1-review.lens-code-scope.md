```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each hunk of cc380ea65 to the goal points of the decision record, and report unrequested changes and goal points that no change builds.

**Decisions** (decision record alone; there are no `Added after Discussion` entries):
- **G1:** state the no-`cd` rule, with its alternatives (an absolute path, `git -C &lt;dir&gt;`, `env -C &lt;dir&gt;`), in the brief that read-only subagents get. `_lym/discussion/decision-record.md:20`
- **G2:** first check whether those subagents' briefs already carried the rule. `_lym/discussion/decision-record.md:21`

**Changes → decision:**
- **C1:** the new shared constant `SubagentShellDirectoryRule` (`internal/shuttleengine/subagentbrief.go`) builds G1.
- **C2:** the Claude passage appends the constant (`claudeengine/subagents.go:87-89`), and its doc comments change (`subagents.go:1-3,55,70-71`). This builds G1; the doc comments are forced by C2.
- **C3:** the Codex passage appends the constant (`codexengine/subagents.go:36-37`), and its doc comments change (`subagents.go:1-3,30`). This builds G1; the doc comments are forced by C3.
- **C4:** the `claudeengine/doc.go:498` sentence is forced by C2.
- **C5:** the test rows (`claudeengine/subagents_test.go:70,79,85`; `codexengine/prepare_test.go:1209`) are forced by C2 and C3.
- No change is unrequested scope. Briefing every fresh subagent rather than only read-only ones is a superset of G1's audience and needs no trailer, since the goal says "Consider stating" and names no narrower carrier.

**Decision → changes:**
- **G1:** built by C1–C3, but only partly (finding 1).
- **G2:** no change builds it, and no evidence of the check is anywhere in the range (finding 2).

**Findings:**

1. **MEDIUM · scope · `internal/shuttleengine/codexengine/subagents.go:33-37`** (also `claudeengine/subagents.go:74-77`)
   G1 is built only where the passage names an effort, so some sessions that spawn subagents never get the no-`cd` brief.
   - On Codex, `subagentEffort` (`codexengine/subagents.go:20-26`) returns "" when `codex.efforts` does not list the agents effort. `subagentPassage` then returns "", and the sentence is dropped. The `EffortCodexDoesNotList` row in `prepare_test.go:1167` exercises this path.
   - On Claude, a launch without an agents config gets no passage either; the summary admits this at `_lym/landing/summary.md:19-20`.
   - The rule has nothing to do with effort, so G1's "the brief that read-only subagents get" is only partly delivered.

   Fix: emit `SubagentShellDirectoryRule` independently of the effort branch in both engines' `subagentPassage`.

2. **LOW · scope · `_lym/landing/summary.md:4-6`**
   G2 asks to check whether the subagents' briefs already carried the rule, and the range shows no check or its result.
   - The commit message (cc380ea65) does not mention it.
   - The summary asserts that "A fresh subagent does not reliably get it" without saying what was checked. For example, it does not say whether a Claude Code subagent loads `CLAUDE.local.md`, where `heddleengine/shipped.json:21` (`lym-shell-directory`, target `agents-file`) already renders the rule. It also does not say whether a Codex `spawn_agent` child reads `AGENTS.override.md`.

   Fix: state in the change description what was checked and its outcome per engine, or drop the unsupported claim.

No tool calls made. No throwaway repositories created.
