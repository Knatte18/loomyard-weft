```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round-1 change set. I found nothing that disagrees with it.

No findings.

What I checked:
- **File headers and test doc comments.**
  - `detachfront_integration_test.go`: the added plan-edited step falls under the header's "card lines" coverage.
  - `scopes_integration_test.go`: the header says each test is a flow of `reset`-started steps. `TestGateTest_DotnetBuildStep` is now that shape (three `f.step` calls), which matches its sibling flows.
  - `TestGateTest_DotnetBuildStep`'s doc comment, "runs the shared build of a dotnet scope in tier0's slots and fails the call with its exit", still holds for its first step.
  - The `TestGateTest_LiveFlowsOverOneHub` comment ("every flow starts from its own gate config and leaves the slots free") still holds. The new steps write `defaultConfig` first, and the env-file and `cmd/lym` cleanups leave no state for the later steps.
- **Twins of the F2 guard.** `gatecore.EndsStrayLine` and its `ATestRunHasNoLineToEnd` row still decide on the verb, as the review's fix says to keep them. The new `facts.Verb == verbCardVerify` guard in `endStrayLine` agrees with them. `verbCardVerify` is `gatecore.VerbCardVerify`, set in `detachrun.go:67`.
- **F4.** `PhaseText` is still exported, and its remaining phase texts are pinned through `DecideGoing` (the two added rows plus the existing state-only, state-and-tier and state-and-line rows). `TestPhaseText` has no remaining reference.
- **F3.** The merged `TestStatus` keeps every earlier literal and expected value unchanged; no stale reference to the three old test names remains in the diff.
- **Tooling-name rule.** The new comments and step names name no tooling.
- **Study report.** The study outcome in `docs/research` (commit `08a1f0dc7`) says non-farm integration tests "run as flows over shared hubs". It makes no claim about which live steps were cut or restored, so restoring them leaves it accurate.

Tool calls:
1. `sed -n 1,20p` of `scopes_integration_test.go`, `grep` for the `TestGateTest_DotnetBuildStep` doc comment, and `git show 08a1f0dc7` filtered for study claims. My context held neither the scopes file header, the doc comment above that test, nor the study commit's text.

No throwaway repositories created.
