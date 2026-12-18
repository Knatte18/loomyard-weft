```yaml
lens: fix-claims
outcome: reported
```

fix-claims: I checked every claim the fix added or rewrote in `_lym/discussion/decision-record.md` against the code at HEAD.

**MEDIUM: D9's new Bound says a refused cold restore "halts for the operator".**
- Changed text: "Bound: a hub's first cold restore whose requests pass `session_bytes` is refused and halts for the operator, who raises the budget from a host shell".
- Problem: no code at HEAD turns tenter's budget refusal into a halt that waits for the operator.
- Evidence: every non-test Go file under `internal/` that mentions "budget" belongs to the shed's own verify budgets (`internal/loomshed/verifybudget.go`, `internal/sheddriver/*`). None reads tenter's budget event or marks a run halted on it.
- What the code does: a refused download fails the restore command, and the run sees a failed build or gate. D9's existing sentence covers how the operator hears of it: the budget event is sent to the orch.
- Better wording: the restore is refused and fails until the operator raises the budget. The fixer took "halts for the operator" from the review's proposed fix without a code site behind it.

**LOW: D4's new Bound says "Only a start that carries its hub's tent settings looks in the cache".**
- Problem: D4 now has Codex's Prepare add the per-hub cache as a writable root, but it does not say this happens only while tenting is on.
- Evidence: `readyHome` (`internal/shuttleengine/codexengine/codexengine.go:391-424`) adds every configured root that exists, with no tenting check.
- Consequence: a Codex session running untented could write a tool config into the cache, and later tented starts would follow it. The planting bound then reaches past tented sessions.
- The sentence is true only if the Codex root is added just for tented starts. D4 should state that, or the Bound should count untented Codex sessions among the writers.

**Claims that hold:**
- `startTempDir` takes the caller's `TMPDIR` only when it lies directly under lym's temp root (`internal/tenting/tenting.go:493-500`).
- The `lym-temp` grant exists (`internal/tenting/agentpolicy/grants.yaml:123`).
- `createGoCachesAhead` runs before an engine prepares a launch (`internal/shuttleengine/tenter.go:652-668`).
- `readyHome` assembles Codex's writable roots.
- `codeRunPath` builds the code-run `PATH` from lym's own environment (`internal/shuttleengine/tentaccount.go:206`).
- The two tented `PATH` sites are right. The third site, `outerPathTail` in `ShimLine` (`paneline.go:91`), builds an untented line, so it does not undercut "both places".
- The C# farm entries with literal values match `internal/langtable/languages.yaml:118-129`.
- The tenter v0.12.0 refusal line and its "drop required: true and approve again" way forward match `cli/command.go:571-572`.
- `docs/nested-starts.md` (What the two conditions do not prove) supports the nested-start bound.
- The lock counts hold: 102, 7 and 14.
- The NuGet.Config contents and the `DOTNET_CLI_HOME` string in `NuGet.Common.dll` hold.
- On Neve, the fnm `readlink` result holds, and neither npmrc file exists.
- The test tiers hold: `TestCodeRunConfinement` and `TestRunner_StartsSessionsInTenter` are tier 0, `TestConfinement_CheckProbesReads` is tier 1, `agentpolicy_hub_linux_test.go` is tier 1, and `TestForAgent` and `TestConfinement_Line` are tier 0.
- `_tenter/grants.yaml` is tracked in the Bolt checkouts I checked (LYMHUB and lym-csharp).

I created no throwaway repositories.

Tool calls:
- One Bash call, because my context did not show these: the `lym-temp` grant in the policy, the tiers of `TestCodeRunConfinement` and `TestConfinement_CheckProbesReads`, the `ShimLine` site in `paneline.go`, whether `_tenter/grants.yaml` is tracked in the Bolt checkouts, and which Go files handle a budget.
