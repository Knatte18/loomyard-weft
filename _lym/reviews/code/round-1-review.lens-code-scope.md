```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the goal points of the decision record.

## Goal points
The record has no `Added after Discussion` entries.

- **G1 (rank 3):** every run session's settings deny, under `permissions.deny`, each agent type its role never uses.
  - Built by C1 and C3.
- **G2 (rank 9):** every run session's settings set `includeGitInstructions` to false.
  - Built by C2, with C3's `enabled` comment.
- **G3:** the study's outcome and its `docs/research/README.md` entry name ranks 3 and 9 as made.
  - Built by C7.

## Changes, grouped by purpose
- **C1:** `scope.go` adds `ScopeConfig.AgentsOff`, `agentTypeDenyFormat`, `scopePermissions` and `sessionScope.Permissions`, and fills the deny list for each non-orch session. Traces to G1.
- **C2:** `scope.go` adds `sessionScope.IncludeGitInstructions` and sets it to false for each non-orch session. Traces to G2.
- **C3:** `template.yaml` gains the `agents_off` list (`claude`, `claude-code-guide`, `Explore`, `Plan`, `statusline-setup`) and an extended `enabled` comment. Traces to G1 and G2.
  - These are the types report row 131 says no run used, so the list matches the goal's "its role never uses".
- **C4:** `config_test.go` expects `AgentsOff` in the loaded template. Forced by C3.
- **C5:** `scope_test.go` adds the new keys, the deny rows, the `WriterWithNoAgentTypeOff` row and the opened-session permissions assertion. Forced by C1 and C2.
- **C6:** the `scope.go` file header, the `resolveSessionScope` doc, `doc.go` and `docs/overview.md` describe the new keys. These docs are made stale by C1 and C2, so the change is forced.
- **C7:** the report preamble outcome and the README entry. Traces to G3.

Every goal point is built and every change traces to one, apart from the reach finding below. No commit carries a `Pattern-Departure:` trailer.

## Findings

1. **LOW · scope** · `internal/shuttleengine/claudeengine/scope.go:127-138`
   - The cuts reach every non-orch session, not only run sessions. Opened sessions in a hub get them too, among them the board session.
   - G1 and G2 both say "every run session's settings", and report rows 254 and 260 scope both ranks to "every run role".
   - The `!orch` branch also runs on the OpenLaunch path: `command.go:535` calls `sessionScopeFor`, which feeds `writeOpenFiles` (`command.go:568`). The test row `OpenLaunch` with role `board` (`scope_test.go` openLaunchTests) asserts the deny list there.
   - `summary.md` calls this a design decision ("an opened board session included, the same split auto-memory already uses"), but no record entry licenses it.
   - The orch exemption stays within the goal, because the orch session is not a run session.
   - Evidence: `decision-record.md` Goal; `scope.go` diff hunk at `@@ -106,8 +125,16`; `command.go:535`, `command.go:568`; `scope_test.go` `OpenLaunch` row.
   - Fix: either let the cuts reach run sessions only, by keeping them off the OpenLaunch scope for non-orch roles, or have the parent record a ruling that admits opened non-orch sessions.

Tool calls: none, since every fact cited was already in context.
Throwaway repositories created: none.
