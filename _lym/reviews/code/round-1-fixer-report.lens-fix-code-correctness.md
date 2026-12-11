```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (lens fix-code-correctness).

No findings.

I walked through each changed function with a concrete input:
- **`heddleengine.ShellDirectoryRule`:** for the shipped entry `lym-shell-directory`, `strings.Cut` on `"\n\n"` gives `Never \`cd\`: reach another directory through an absolute path, \`git -C &lt;dir&gt;\` or \`env -C &lt;dir&gt;\`.`, which is the expected rule. It panics only when the embedded store lacks the entry or its heading, and both are build bugs.
- **Claude `subagentPassage`:**
  - With no agents effort on a 5m TTL, the output is the brief, a space, then `subagentGateRule`. `TestPrepare_TellsTheSessionWhatItsSubagentsGet/NoAgentsEffort_BriefStill` pins this.
  - With an effort on a 1h TTL, the output is the effort text, a space, then the brief. The `OneHourRole_NoGateRule` row pins this.
  - The caller at `claudeengine.go:381` keeps its signature, and the passage is never empty now.
- **Codex `subagentPassage`:**
  - With effort `""` and nil skills, the output is the brief alone.
  - With effort `"high"` and skills, the output is the effort sentence, the brief, then the skills sentence.
  - The caller at `codexengine.go:208` is unchanged. The `NoEffortForTheRole` and `EffortCodexDoesNotList` rows now expect the passage item in the launch's developer instructions. If the effort gate came back inside `subagentPassage`, the probe on the passage text would fail. If Prepare dropped the passage, the launch-line check would fail.
- **Test helpers:**
  - `wantInstructionsHead(questionDeny, …, skills)` keeps the old `wantCreelHead` behaviour for every caller and adds the no-effort passage.
  - The switched-hooks site passes `tt.wantDeny` as before, and `usersetup_test.go` passes the spec's own skills.
  - `TestPrepare_SubagentTerms` builds its head without the passage, so the passage is not counted twice.
  - The open-launch expectation in `command_test.go` was reverted, which is correct because `writeOpenFiles` writes only the gate rule.
- **Red-check:** with the brief removed in both engines, all 9 changed rows failed, as the gate report shows.

Further tool calls: none.
