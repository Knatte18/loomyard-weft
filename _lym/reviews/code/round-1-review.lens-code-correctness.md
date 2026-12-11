```yaml
lens: code-correctness
outcome: reported
```

The task: code-correctness lens. For each function and branch the diff changes, run concrete inputs.

**Case list**
- **`claudeengine.subagentEffortText`, effort set (`other="medium"`, byModel fable→high), skills empty.** The text is the effort sentence + `" "` + `SubagentShellDirectoryRule`, and it returns at the `len(skills)==0` branch. Correct: spacing is right, and the sentence ends with `.`.
- **Same, skills `[scribe:prose]`.** The text + `" Its brief names those of your skills…"`. Correct: a single space joins the rule and the skills sentence.
- **Same, `other==""` (no agents config, or the role has no effort).** Returns `""`, so the no-cd sentence is absent. Wrong for the goal (finding 1).
- **`claudeengine.subagentPassage`, effort set, TTL 5m.** Returns text + `" "` + gate rule. Correct.
- **Same, effort set, TTL 1h.** Returns text, with the no-cd rule present. Correct.
- **Same, no effort, TTL 5m.** Returns only `subagentGateRule`, so no no-cd rule (same cause as finding 1).
- **Same, no effort, TTL 1h.** Returns `""`, so no passage at all (same cause).
- **`codexengine.subagentPassage("high", nil)`.** Effort sentence + `" "` + rule. Correct.
- **Same, `("high", skills)`.** Rule + `" Its brief names…"`. Correct.
- **Same, `("", any)`.** Returns `""`. At `codexengine.go:207-208` the effort is `c.subagentEffort(...)`. With agents.yaml giving `xhigh` and `codex.efforts` not listing it, `subagentEffort` warns and returns `""`, and the no-cd rule is silently dropped (finding 2).
- **Text sequence "…takes none. Its brief tells it never to `cd`…".** With the skills sentence absent, "Its" has only the fork subagent of the previous clause as its nearest antecedent. In the Codex text the nearest antecedent is "a `fork_turns: "all"` fork" (finding 3).
- **`SubagentShellDirectoryRule` constant.** No branches. The backtick spans are balanced and it ends in `.`. Correct.
- **Error paths.** None added. In Codex, the passage only grows the developer-instructions item, so the existing argument-cap refusal (`wayForward` at `codexengine.go:213`) can now trigger sooner. Its way-forward still names shortening the skills, which remains valid. No finding.

**Findings**

1. **MEDIUM, design.** `internal/shuttleengine/claudeengine/subagents.go:73-77,87-89`. The no-cd rule is concatenated inside `subagentEffortText`, which returns `""` when `agents.ModelEfforts(role)` gives no fallback effort. A session launched without an agents config, or whose role has no effort, still spawns subagents but gets no no-cd brief; the 5m-TTL path then emits only `subagentGateRule`. The rule has no dependency on effort, but its delivery is gated on it. Evidence: `subagents.go:74-77` (`if other == "" { return "" }`), `subagents.go:64-65`.

2. **MEDIUM, design.** `internal/shuttleengine/codexengine/subagents.go:32-37`, reached from `codexengine.go:207-208`. `subagentPassage` returns `""` for an empty effort. `subagentEffort` returns `""` not only when agents.yaml names no effort but also when `codex.efforts` does not list the configured effort (`subagents.go:22-26`). That second case is an operator-config mismatch that only logs a warning about effort, yet the session silently loses the no-cd brief too. Effort validity and the shell-directory rule are unrelated, but one failure drops both. The change description's "appears whenever the passage names an effort, which the shipped agents config always does" does not cover this Codex path. Evidence: `codexengine/subagents.go:22-26,33-35`; `codexengine.go:207-215`.

3. **LOW, design.** `internal/shuttleengine/subagentbrief.go:8`, as composed at `claudeengine/subagents.go:88-89` and `codexengine/subagents.go:36-37`. The rule opens with "Its brief tells it…" directly after "a fork subagent shares your effort and takes none." (Claude) or "a `fork_turns: "all"` fork shares your effort and sets none." (Codex). The nearest antecedent of "Its" is the fork, which the doc comments say the rule does not target ("each fresh subagent"). The sentence also describes the brief as already carrying the rule rather than telling the session to write it in. A session can read it as a statement about forks, or as a fact needing no action, so the rule may not reach the fresh subagent. Evidence: `claudeengine/subagents.go:87-89`; `codexengine/subagents.go:36-37`; `subagentbrief.go:5,8`.

Created no throwaway repository.

Tool calls:
1. Read `codexengine/codexengine.go:195-215`, to see how `subagentEffort`'s result feeds `subagentPassage`. My context held only the grep hit at line 208, not the surrounding lines.
