```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the board entry's goal points (code-scope lens).

**Changes and what they trace to**
- **C1:** Removes the compaction-only skip of the skills step. This covers `startReload` losing `skipsSkills`, the `reloadStep` and `tickResuming` branches, the three `startReload` callers in `watcher.go` and `watcher_compact.go`, and `State.ReloadSkipsSkills` removed in `state.go` (`ResetForFreshLaunch`, `toIdle`). It traces to G1 and, through the idle boundary path, to G4.
- **C2:** The `doc.go` reload-sequence text, the `Watcher.skills` field comment and the `NewWatcher` and `startAutoReload` doc comments. All are forced by C1. The added `doc.go` line on a typed `/compact` traces to G4.
- **C3:** The `contracts/orchrole/orch-role.md` and `contracts/stencils/orch/orch-template-reload.md` header comments. Both are forced by C1, since the old text said a compaction keeps the skills.
- **C4:** The test edits in `watcher_test.go` and `watcher_compact_test.go`: renames, the skills step asserted, the `assertReload` signature, and `withSkills()` dropped from the two hook-delivered tests. All are forced by C1.

**Goal points and the changes that build them**
- **G1** (send the skill-load turn after every compact or clear: distill, refresh, a cycle lym starts): built by C1. A clear already had the step. `reloadAfterCompaction` covers the watcher's compact cycle (distill) and `startAutoReload` covers the auto-compaction.
- **G2** (the same skills as the launch, from the same source): no change was needed. The watcher gets `c.orchSkills` from `shuttleCfg.Agents.Skills(agentconfig.RoleOrch, nil)` (`internal/orchcli/cli.go:260`). The launch resolves through the same `Agents.Skills(spec.ConfigRole, spec.Skills)` (`internal/shuttleengine/run.go:625`). The launch passes `spec.Skills` as extras where the watcher passes nil, so the lists match only while the orch's launch spec adds no extra skills. That is outside this diff and I raise no finding for it.
- **G3** (verify as for other agents: each skill loaded, and the reply `ok` followed by the skill names in order): built only in part, by reusing the existing step. That step sends `load-skills` through `Runner.LoadSkills`, which carries `SkillLoadMessage`, and settles through `ClassifySkillLoad`, as shuttle's `settleLoadTurn` does. Neither path checks the reply text, so the "`ok` followed by the skill names in order" clause is built by no change. The finding is below.
- **G4** (cover a `/compact` typed by the operator, if lym can see it): built by C1 plus the `doc.go` claim. The idle boundary read (`watcher.go:315-340` → `startAutoReload`) takes any main-chain `compact_boundary`, and `boundarySince` in `claudeengine/usage.go` does not filter on the trigger. So a typed `/compact` reaches the same reload, at the first turn end after it.
- **Added after Discussion entries:** the record has none.

**Findings**

1. **MEDIUM · decision** · `internal/orchengine/watcher.go:1365` (`settleSkillTurn`)
   - **Summary:** the goal asks lym to verify the reply `ok` followed by the skill names in order, and nothing in the diff, or in the shared verification it reuses, checks the reply text.
   - **Evidence:** `ClassifySkillLoad` in `internal/shuttleengine/claudeengine/skillload.go:24-55` classifies only the Skill tool calls and their results. Shuttle's `settleLoadTurn` (`internal/shuttleengine/run.go:1120-1147`) uses only `report.Verified`, `report.Missing` and `report.Unknown`.
   - **Why a decision:** the goal's "as it does for other agents" is met; its "and the reply `ok`…" clause is met for no agent. A fixer can close it only by changing the shared classification for every agent, which widens scope.
   - **Fix:** leave the code in place and defer to the run's parent. The parent either rules that the existing per-skill check meets the goal, or files the reply check as a board note.

No change in the diff is unrequested scope.

Tool calls:
1. grep for `Agents.Skills(` callers: my context had the watcher's skill source but not the launch's, which I needed for G2.
