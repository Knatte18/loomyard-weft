```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions.** The decision record holds the board entry alone. It has no `Added after Discussion` entries.

- **G1:** let a `shared_build` tier run on the farm, either by sending the build's inputs and building on the farm host or by sending the built output (`_lym/discussion/decision-record.md:11`).
- **G2:** weigh this against the self-building tier once `farm-dotnet-timing` gives figures (`_lym/discussion/decision-record.md:12`).

**Per change:**

- **C1:** the per-command env on the wire and its runner merge. This is `farmwire.TierCommand.Env`, `ProtocolVersion` 8, `farmserve/runner.go:155` `replaceEnv(..., sent.Env)`, the farmserve doc line, and the `TestDecodePairing` and `TestRunnerMode` updates. It is forced by C2: the farm build needs its own env without leaking it to the tier's commands.
- **C2:** the build runs first in the farm request (`farmattempt.go:173-189`), `farmTimeout` (`farmattempt.go:236-242`, used at 221 and 425), and the new `build` parameter on `farmRunRequest` and `runFarmAttempt` with its test call sites. This traces to G1: it builds the inputs on the farm.
- **C3:** `farmBar` drops the `SharedBuild` bar and bars `buildOnly` (`farmroute.go:155`), and `execution.farmBuild` is passed by `runFarm` and `rerunOnFarm` (`farmroute.go:251, 288, 298-303`). This traces to G1, the routing that lets the tier reach the farm.
- **C4:** `rerunAfterFarm` runs the call's build before the local rerun (`farmroute.go:373-378`). It is forced by C3: this path now handles `shared_build` tiers.
- **C5:** the `buildsFirst` helper (`build.go:119-121`) and its use in `run.go:656`. It is forced by C3 and C4, which share one predicate.
- **C6:** the unused `tierSharedBuildLeaf` constant is removed (`keynames.go`). It is forced by C3, which removed its only reader.
- **C7:** the docs: `gatecli/doc.go:268-274, 508`, `farmroute.go:124`, `docs/dotnet-hub.md:108-112`, `docs/overview.md:1093`, and the research preamble and index (`farm-dotnet-live-trial.md:15-16`, `README.md:247-248`). They are forced by C1–C4; the research update is required by `PATTERN-research-preamble`.
- **C8:** the test changes: the `TestFarmRunRequest` build case, the `TestFarmBar` rows, and `TestFarmListenerLifeCycle` tier5 (`farmrun_integration_linux_test.go:430-433`). They are forced by C2 and C3.

**Per decision:**

- **G1** is built by C2 and C3, with C1 and C4–C8 forced by them. Of the two options the entry offers, it takes "send the inputs and build on the farm".
- **G2** is built by no change, and needs none. The entry makes the weighing conditional on `farm-dotnet-timing` figures. None exist: `docs/research/farm-dotnet-live-trial.md:79,110` says no farm run gave a build or test time, and `_lym/landing/summary.md:34-35` says the same. Nothing in the diff contradicts G2, and the weighing cannot be done in this diff.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and neither goal point is left undone in a way the diff could fix. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. I created no throwaway repository.
