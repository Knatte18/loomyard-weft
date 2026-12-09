```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each changed function and branch of the diff with concrete inputs.

**List: function or branch, the case I ran, the result**

1. **`subagentPassage`, TTL `1h`, agents config with an effort** (`subagents.go:57-61`): returns the effort text alone. No gate rule. Correct.
2. **`subagentPassage`, TTL `1h`, empty agents config**: `subagentEffortText` returns "", and so does the function. No passage is prepended (`claudeengine.go:376-379`). Correct.
3. **`subagentPassage`, TTL `5m`, empty agents config**: returns `subagentGateRule` alone. Correct.
4. **`subagentPassage`, TTL `5m`, effort set, skills nil and skills present**: returns the effort text, a space, then the rule. Correct.
5. **`subagentPassage`, TTL "" or an unknown value**: cannot occur. `resolvePromptCacheTTL` (`command.go:147-167`) validates every value against `{"5m","1h"}` before Prepare reaches it. No path to cover.
6. **Prepare passes `promptCacheTTL` into `subagentPassage`** (`claudeengine.go:240, 376`): it is the same resolved value as the launch line's `CLAUDE_CODE_PROMPT_CACHE_TTL`, and a resume resolves it from the same `spec.Role`. Correct.
7. **`buildLaunchCmd` and `buildResumeCmd`** (`command.go:379, 675`): the subagent variable gets `promptCacheTTL`. For role `webster` with the template it is `1h`, for role `driver` or an unmapped role `5m`. It matches the main variable in every case. Correct.
8. **OpenLaunch exports** (`command.go:551-552`): both exports take the resolved `promptCacheTTL`. Correct for the env variables. The open-session gap is finding 1 below.
9. **`validPromptCacheTTLs` keyed by `oneHourPromptCacheTTL`** (`command.go:127-130`): the set of accepted values is unchanged. Correct.
10. **Manifest notice candidate** (`manifest.go:259-277`): it now carries the longer passage. A 5m role whose agents config names no effort now lists `subagent-passage` while Codex lists none. That needs a config with no `agents.efforts.default`, which `internal/agentconfig/template.yaml` makes required, so no parity break arises from shipped or valid config. Correct.

**Findings**

1. **MEDIUM, class `design`.** Location: `internal/shuttleengine/claudeengine/command.go:551-552`.
   - **What is wrong:** an opened session (`lym shuttle open <role>`) on a role below one hour now gives its forks a 5m cache. Nothing tells it to keep gate calls out of them. A fork's foreground `lym gate test` in such a session is moved to the background after 180 seconds again, with no rule against it.
   - **Evidence:**
     - OpenLaunch exports `promptCacheTTL` as the subagent TTL (`command.go:551-552`).
     - `writeOpenFiles` writes `appendPromptText("", nil)` (`command.go:594`), so the open session's appended prompt holds no subagent passage and no `subagentGateRule`. When `creelFlagDirForHook == ""` there is no appended prompt at all (`command.go:526-531`).
     - An open's role is any operator-given strand role (`internal/shuttlecli/open.go:89`, `internal/shuttleengine/open.go:117-119`). It falls to `claude.prompt_cache_ttl` (5m) unless the role is mapped.
     - The new `doc.go` passage says "A session on a shorter TTL is therefore told in its subagent passage to keep gate calls out of its subagents and forks" (`doc.go` diff lines 162-167). That does not hold for the open line.
   - **Fix:** put the gate rule into the open session's appended prompt when its TTL is under one hour, for example by passing `subagentPassage`'s gate part to `writeOpenFiles`. Otherwise narrow the doc sentence and record the open-session gap.

No throwaway repositories created.

Tool calls:
1. Read `OpenLaunch`'s body (`command.go:470-560`). The manifest held only its export lines, not how its appended prompt is written.
2. Read `writeOpenFiles` and the callers of `OpenLaunch`, to see whether the open session's appended prompt carries the passage.
3. Read `internal/shuttleengine/open.go` `Open` and the `OpenSpec` literal, to see which roles an open session takes.
4. Read the subagent-passage notice candidates of the Claude and Codex manifests and Codex's `subagentPassage`, to check whether parity changes now that Claude emits the passage without an effort.
5. Read `internal/agentconfig/template.yaml` and Codex's `subagentEffort`, to check whether an empty effort can occur in valid config.
