```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: which test would catch a break in each critical behaviour the diff adds, and whether the diff adds redundant or narrow tests.

**Per critical behaviour, the test that pins it:**

1. **Subagent TTL equals the role's main TTL on the launch line.**
   - The 5m case is pinned by the `posixEnvLead`/`pwshEnvLead` rows of `TestBuildLaunchCmd`, which now expect `SUBAGENT…='5m'` beside `PROMPT…='5m'` (command_test.go:118-121).
   - The 1h case is pinned by the `prompt_cache_ttl_one_hour` row (command_test.go:88-94).
   - Together they fail if the old constant comes back, or if 5m is hard-coded.
2. **Subagent TTL on the resume line.**
   - Pinned by the shared env leads and the `prompt_cache_ttl_one_hour` resume row (command_test.go:949).
3. **Subagent TTL on the open lines.**
   - `TestOpenLaunch` checks it through `openLines`, which now expects `ttl` in both exports (command_test.go:135).
   - It has rows at 5m (mapped `orch`) and at 1h (unmapped default), command_test.go:445-456.
4. **Gate-rule passage appears for a TTL under an hour and is absent at 1h.**
   - Pinned by `TestPrepare_TellsTheSessionWhatItsSubagentsGet`: the `WithSkills` and `WithoutSkills` rows (5m) expect it, and `OneHourRole_NoGateRule` (webster, 1h) expects it absent (subagents_test.go:305-322).
5. **Gate rule is emitted when agents names no effort (the `text == ""` branch).**
   - Pinned by `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`, which runs with an empty `shuttleengine.Config{}` and expects exactly deny notice + trust sentence + `"\n\n" + subagentGateRule` (settings_test.go:981).
6. **Gate-rule position before the standing passages, and its absence for `orch`.**
   - Pinned by `TestPrepare_AppendsStandingPassages`: the `sentences` value, and the `claude orch` row expecting no rule (prepare_test.go:623, 651-655).
7. **darn's ungated Step 4 tells subagents to run no gate.**
   - This is stencil static prose, so it is exempt.
   - `spec_test.go`'s `ungatedSubagentGate` constant was already there at the base and is only reworded. The diff adds no new prose assertion.

**Narrow or redundant tests:** none.
- The only new case is the row `OneHourRole_NoGateRule` in an existing table.
- No new top-level test was added.
- No assertion was loosened. The changed expectations in prepare_test.go and settings_test.go each became stricter, by appending the gate rule exactly.

**Findings:** none.

Tool calls:
1. grep of `promptCacheTTLAssignment` and the 1h/webster rows in command_test.go — my context lacked the helper and the 1h rows that pin the subagent TTL.
2. sed of command_test.go:85-100 and :440-458, plus the diff stat — to confirm the 1h launch row and the TTL rows of `TestOpenLaunch`, which my context did not hold.

No throwaway repositories were created.
