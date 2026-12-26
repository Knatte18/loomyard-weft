```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected-set lens, meaning what the diff forces outside the lines it touches.

**List: per change, the set I found**

1. `*UnrestoredError` from `worktreePackages`/`WorktreeDependencies`, and the stricter `hasCurrentRestore`
   - Callers: both `WorktreeDependencies` calls in `farmDependencies`, and the loop over extra toolchains, which still warns and skips. Covered.
   - Assertion: `dependencies_test.go`, `DotnetAProjectNeverRestoredIsRefused`. The text it looks for is still in the new message. Covered.
   - Docs: `farmcaller/doc.go` and the `WorktreeDependencies` comment. Covered.
2. `farmDependencies` now returns an error, and a failed restore refuses a pinned call
   - Callers: `placeTier` and `TestFarmDependencies`. Covered.
   - `placeTier`'s callers, `placeRun` and `rerunOnPeer`, both handle a code or a cause. Covered.
   - Docs: `farmdoc.go:381` is **not correct** (F1), and `docs/gate-farm.md:952` with `:992-1000` is **not covered** (F2).
3. The restore runs on this machine, outside any slot
   - `PATTERN-gate-slot` governs builds, tests and verify runs, and the existing dependency gathering starts toolchain programs outside a slot too. No conflict.
   - `PATTERN-child-processes`: the process starts through `spawn`. Covered.
4. `dotnetSwitches` in `gateEnv`
   - Users: `run.go:265`, `worktreebuild.go:78` and `gateSetEnvNames`. Covered.
   - Asserted by `TestGateEnv_…`. Covered.
   - Docs: `gatecli/doc.go` and `docs/dotnet-hub.md`. Covered. `internal/envconfig/doc.go:13` is **not covered** (F3).
   - `reedengine`, `languageconfig` and `unusedimports` read `proc.BuildServerOffEnv`, which is unchanged.
5. Distinct error lines in place of the last one
   - `tierFailedRun`, `vstestCounter`, the `Unparsed` interface comment, `mergeCopies`, `reportLines`, both table tests and `gatecli/doc.go`. Covered. No reference to `lastErrorLine` is left in Go code.
   - Outcomes of earlier studies: **not covered** (F5).
6. `NuGetAudit=false`
   - `languages.yaml`, `netkit/languages.go`, `farmserve/language_test.go` and `docs/gate-farm.md`. Covered.
   - `lymnet/farmserve/doc.go:555` is **not covered** (F4).
7. Rule documents
   - No PATTERN entry or `pattern/` file describes the changed behaviour wrongly, and the directive declares no PATTERN change.
   - The csharp-farm-trial preamble and its index entry are updated together. No stencil or spec names the changed outputs.
8. Commit messages
   - Each commit has a `Root-Cause:` trailer naming the defect its diff removes. There is no `Pattern-Departure:` trailer, and I found no need for one.

**Findings**

- **F1. MEDIUM, consistency, `internal/gatecli/farmdoc.go:381`**
  - Summary: the doc says a call "that waits on peers alone" is refused when the restore fails, but the code refuses only a pinned call.
  - Evidence:
    - `farmdoc.go` names a language this machine is kept off beside the `farm` and finalize calls that wait on peers, and says such a language "weighs only its peers".
    - `farmchoice.go:150` tests `e.farmPinned()`, which does not read `e.keptOff` (`farmchoice.go:498-500`). A kept-off row whose restore fails therefore gets `placement{cause}`, and `placeRun` runs it on this machine.
    - The writer's summary says this local run is intended.
  - Fix: name the calls exactly (host `farm`, or a finalize call placed as `farm`), and say that a kept-off language's run goes here.

- **F2. LOW, consistency, `docs/gate-farm.md:952`**
  - Summary: the new text says only "a call whose host is `farm`" is refused, "and any other call runs on the hub's machine". A `--gate finalize` call with no `--host` is refused too.
  - Evidence:
    - `farmPinned` includes `finalizeOnFarm()` (`farmchoice.go:499`).
    - The same file, in its paragraph on finalize calls (about line 996), still says "a run that cannot be sent to any farm" runs on the hub's machine for finalize calls, and that a host-`farm` call behaves the same way. A failed restore is now an exception to that.
  - Fix: name the finalize call at line 952, and add the exception to the later paragraph.

- **F3. LOW, consistency, `internal/envconfig/doc.go:13`**
  - Summary: the env module's doc names only the build-server switches as forced over a module variable. Gate runs now force `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE` as well, so a hub's value for it is dropped there.
  - Evidence: `gateenv.go`, where `withDotnetSwitches` removes hub entries of that name. `reedengine/panebin.go:72` still drops only the build-server names, so panes differ from gate runs.
  - Fix: add that gate runs also force the workload update switch, and that strand panes do not.

- **F4. NIT, consistency, `lymnet/farmserve/doc.go:555`**
  - Summary: the package doc lists what a .NET run's settings turn off ("telemetry, first-run notices, the developer certificate, workload notices and build node reuse") and lacks the vulnerability audit.
  - Evidence: `languages.yaml:146` adds `NuGetAudit=false` to those settings.
  - Fix: add NuGet's vulnerability audit to the list.

- **F5. NIT, consistency, `docs/research/README.md:326`**
  - Summary: two earlier studies' outcomes still say the gate "now names" the last error line, which this diff replaces with every distinct line.
  - Evidence: `README.md:282` and `:326`, `csharp-run-trial.md:11` and `farm-dotnet-live-trial.md:14`. These record what was done at the time, so the handler may accept them as history.
  - Fix: if kept, change the "last error line" wording in both preambles and both index entries together.

**Tool calls**

1. Searched docs, rules, stencils, specs and code for "last error line" and the build-server switches. My context held only the `gatecli` hits.
2. Searched docs and config for restore and farm-host wording, and read the outcomes of the related studies. My context lacked the docs outside the changed hunks.
3. Searched for readers of the row's run settings and for restore text in `closing.go` and `farmserve`. My context lacked them.
4. Read `envconfig/doc.go`, `farmserve/doc.go`, and the finalize and pinned paragraphs of `gate-farm.md`. The earlier searches pointed there, and my context lacked the text.

I created no throwaway repository.
