```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens review. Each decision's state, traced against the code that already writes or reads it.

**Paths traced**

- **D7, stencil seeding.** Held for the queue hub only. Broken against the D7 acceptance criterion.
  - Survives: `seedStencilCopies` (`internal/loomcli/hubfixture_helper_test.go:121-150`) can stand in for the queue hub's `stencilkit.Seed(t)` at `finalize_queue_integration_test.go:67`.
  - Breaks: other tests still seed outside the cache and the record says nothing about them.
    - tier0: `start_driver_test.go:122-123,324-325`, which calls `SeedInto` and then `SeedEngineBlockCopies(t, stencilsDir, "fake")`; `halt_test.go:58`; `gatefixer_test.go:51`.
    - tier1: `stencilpins_integration_test.go:32`, `autonomy_integration_test.go:96`, `wiring_publish_integration_test.go:193`.
- **D5, push backoff between split flows.** Held. The backoff host comes from `gitexec.remoteHost`, not `HostOf` directly (`internal/gitexec/hostgate.go:57-66`). `remoteHost` resolves `origin` to its configured URL and then calls `hostwait.HostOf`. A local-path origin gives an empty host, and `Gate.Wait` returns at once (`hostwait.go:83-86`). The other backoff is runpusher's per-target interval (`internal/runpusher/run.go:543-553`). It lives in each hub's own push ledger, so split flows over separate hub copies don't share it either.
- **D1, traced call.** Held. No gate or git kit strips `GIT_TRACE2_EVENT`; the only uses are `cmd/testtiming/census.go:54-55` and a gitkit test. `-count=1` gets past Go's test cache.
- **D4 and D7, registered templates.** Held. `hubforge.CopyRegistered` (`internal/hubforge/template.go:441`) builds each key once per binary, and `runsHubStartStates` (`runshub_helper_test.go:23-62`) is the one registry a new start state joins. The traced count includes template builds.
- **D8, builder cap.** Held. The `fabricengine` counter counts call sites in hubforge and gitkit and skips `HermeticGitEnv`. D7's `CopyRegistered` and registration calls count, and the rows D3 moves out of the package don't.
- **D6, serial tests.** Held. The tests calling `t.Setenv`, such as `stencilpins_integration_test.go` with `FABRIC_SKIP_GIT` and the `prepush_skip` tests, stay serial because their variables are read in process. Their existing paths don't conflict with the 1 s bound. Whether they meet it is a measurement question, outside this lens.
- **D10, preamble.** Held. `cmd/lym/researchpreamble_test.go` checks that the report's status and its index outcome agree. D10 keeps the status as the parent branch has it, so three tasks updating it in sequence pass.
- **D3, runpusher extraction.** Held. `decideParentPush` (`internal/runpusher/parent.go:609`) already decides over plain candidates. Extracting the owed-tip and record-selection rules next to it meets no other writer.

**Findings**

1. MEDIUM, class `consistency`, location `_lym/discussion/decision-record.md` (D7 acceptance criterion: "no test seeds stencils outside the per-binary cache").
   - Summary: the criterion covers every test, but D7 itself names only tier1 and tier2 hubs and the queue hub's `stencilkit.Seed` call.
     Tier0 and tier1 tests that already seed stencils themselves are left unaddressed:
     `start_driver_test.go:122-123`, `halt_test.go:58`, `gatefixer_test.go:51`, `stencilpins_integration_test.go:32`, `autonomy_integration_test.go:96`, `wiring_publish_integration_test.go:193`.
     The cache (`hubfixture_helper_test.go:121-150`) holds only what `SeedInto` writes, not the `SeedEngineBlockCopies` "fake" engine-block copies the start-driver tests need.
     So the criterion as written fails against existing tests, or forces them onto a cache that lacks their files.
   - Fix: scope the criterion to the tier1 and tier2 hubs D7 covers, or have D7 state which other seeders stay and why.
   - Evidence: `internal/loomcli/start_driver_test.go:122-123`, `internal/loomcli/hubfixture_helper_test.go:121-150`, `internal/loomcli/gatefixer_test.go:51`.

**Tool calls**

1. `stencilpins_integration_test.go` head, `start_driver_test.go:115-130`, `hubfixture_helper_test.go:100-150`: the manifest listed the seed sites but not what each seeds or what the cache holds.
2. Callers of `HostOf` and `hostwait` in runpusher, loomcli and fabricengine, plus the hubforge registration API: the manifest had `HostOf` but not where the backoff host is computed.
3. Callers of `hostwait.Gate` and `HostOf` repo-wide: call 2 found no caller in runpusher.
4. `internal/gitexec/hostgate.go:30-70` and the runpusher backoff and interval lines: the host-resolution path one hop beyond `HostOf`, and the second backoff.
5. `GIT_TRACE2` uses in the gate, git kits and testtiming: to check whether anything strips the trace variable D1 relies on.

I created no throwaway repositories.
