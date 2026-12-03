```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on concrete inputs and report the wrong results.

**Per function or branch: the case I ran, and whether it is correct**
- `worktreeModules`, go.sum with a mod-only line followed by a full line for the same version: MetadataOnly goes false. Correct.
- `worktreePackages`, lock file with a Project entry, a case-differing duplicate and a `bin/` lock: correct. With a `testdata/.../obj/project.assets.json` holding invalid JSON, or one unreadable subdirectory, the whole walk fails. Finding 2.
- `exactVersion`, inputs `[8.0.0, 8.0.0]`, `[, ]`, `[1.0, 2.0)` and `[6.0.36]`: correct.
- `DependencySource.Archive`, empty missing list: empty archive, Size 0, Write writes nothing. Correct. Unknown language: error. Correct.
- `moduleArchive` with a lacking module that `go mod download` does not fetch: error. Correct, unchanged from the base.
- `packageArchive`, prefix missing from the locals output: error. Package without `.nupkg.metadata`: error naming `dotnet restore`. Whole package: markers go last within each package. Correct.
- `DependencyArchive.Write`, a file changed after measuring: size mismatch error. Correct.
- `writeDependencyFile`, owner-exec file: mode 0755, otherwise 0644. Headers are deterministic. Correct.
- `lackingDependencies` / `missingDependencies`, id `../x`: counted missing. Unknown language: all missing. Correct.
- `CallerToolchain` (go): two-line output, correct. Dotnet absent: error, and the listener falls back to `Toolchain{Language}`. Correct.
- `CallerToolchain` (dotnet) across worktrees: wrong toolchain for a worktree whose `global.json` selects another SDK. Finding 1.
- `dotnetRoot`, prefix-only version `10.0.11`: no match. Path in brackets: its parent. Correct.
- `writeToolchainRoot` dotnet keep filter: `sdk` kept, `sdk/9.0.100` dropped, `sdk-manifests/...` kept. Correct.
- `sendsToolchain`, same version under the other language: sends. Empty version: no send. Correct.
- `receiveDependencies`, unknown language, short stream, symlinked component, upper-case NuGet id and marker ordering: each correct. Two concurrent runs installing one package: the second keeps the files already there, and the markers land after the first run's files. Correct.
- `installFile` under umask 077 with an owner-exec staged file: Chmod restores 0755. Failed copy: temp file removed. Correct.
- `dotnetLanguage.cacheItems`, missing folder: nil. Version directory: one item. Stray top-level file: file item. Correct.
- `goLanguage.cacheItems` / `moduleCacheItems`, refactored: same items as the base. Correct.
- `ramRoot.cacheItems`, prebuilt plus every language: equal to the base for Go. Correct.
- `runRequest`, prebuild with a dotnet toolchain: refused with a way forward. Go env set: the same entries as before (home settings, then Go settings). Correct.
- `findToolchain`, unknown language, empty version with no program on PATH, invalid version and absent version: each refused. Correct.
- `dotnetLanguage.runSettings` with the program as a link: DOTNET_ROOT is the directory of the resolved program. Correct.
- `machine.state`, no toolchain directories: GoVersions and Toolchains both `[]`. Correct.
- `openToolchainStream` / `storeToolchain`, python, `../x`, a dotnet distribution without its host program: each refused, staging removed. Correct.
- `removeToolchainStaging`, staging directories in both language directories: removed. Correct.
- `prepareInstallDirs`: each language directory 0755. The Go path is still `/var/lib/lymfarm-go`. Correct.
- `layOutTree`, DependencyBytes &gt; 0 with an unknown language: error. Correct.
- `answerLease`, request.Language empty with no dependencies: nil. Correct.
- `farmRoute` / `farmLanguage`, vstest with Results "" or trx, and each scoper: correct.
- `runFarm` with a dotnet language: program empty, so `dotnet` runs from PATH. Correct.
- `runFarmAttempt` counting for a multi-invocation vstest tier: block state not reset between invocations. Finding 3.
- `newChildMarker`: `rand.Text` gives `[A-Z2-7]`, a valid env-var name. Sweep and cap match the whole entry. Correct.
- `RunInit` env: only `LYM_GATE_TEST_PID=` is dropped, the rest is inherited as before. Correct.
- `runProbeUntilStarted`: ETXTBSY on 5 starts returns the last error. ctx ends during a wait: the busy error is returned. `opts.After` is defaulted at serve.go:154. Correct.
- `scheduler.weigh` message: backtick-joined names. Correct.
- `RestartListener`, EADDRINUSE then success: retries for up to a minute. Correct.

**Findings**

1. **MEDIUM, design.** Location: `internal/farmlisten/provision.go:44-70`, called from `internal/gatecli/farm.go:139-142`.
   - Summary: `CallerToolchain` runs `dotnet --version` and `--list-sdks` without a Dir. They run in the listener's cwd, which is the anchor of whichever worktree started the listener. Only that worktree's `global.json` picks the one SDK that ships to the farm. Every run of the hub is then stamped with that toolchain (`socket.go:215`).
   - Effect: a worktree whose `global.json` pins or rolls to another SDK finds no matching SDK on the farm. `dotnet` fails there, the farm result stands as a failed tier (a false red) instead of falling back, and no later run corrects it while the listener lives.
   - Evidence:
     - `runToolchain` at `internal/farmlisten/provision.go:97-101` (diff 005, lines 97-101) sets no `cmd.Dir`.
     - `internal/gatecli/pair.go:436-437` (`cmd := exec.Command(lym, "gate", "farm", "listen")`; `cmd.Dir = location.AnchorPath()`).
     - `writeToolchainRoot` keeps that one SDK alone (diff 005, lines 168-174).
     - `socket.go:215` overwrites `RunRequest.Toolchain`.

2. **LOW, design.** Location: `internal/farmlisten/dependencies.go:143-187`.
   - Summary: `worktreePackages` returns an error for the whole worktree on any unreadable directory, or on any `packages.lock.json` or `obj/project.assets.json` that does not decode, a test fixture included. `farmDependencies` turns that into a cause, so every tier of the hub stays on this machine for as long as that file exists. A `foreign or broken file` is not skipped.
   - Evidence: diff 004, lines 144-146 (`if err != nil { return err }`), 156-158 and 168-170 (`readJSON` error returned). `internal/gatecli/farmchoice.go` `farmDependencies` returns `err.Error()` as the cause (diff 011, lines 194-197).

3. **LOW, design.** Location: `internal/gatecli/farmattempt.go:358`.
   - Summary: a vstest tier on the farm feeds every invocation's output into one `vstestCounter` and never calls `startInvocation`. A summary or failed-test block one invocation leaves open, for example a crashed testhost that printed no `Total time:`, carries into the next invocation's lines: outcome-count lines are counted twice or failure lines are misattributed. The local path resets that state per invocation. The no-test notice is not printed for farm runs either.
   - Context: this diff opens the vstest route to the farm, so the gap is new.
   - Evidence:
     - `internal/gatecli/tierrun.go:808-812` (local reset: "A summary or a failure block the last invocation left open ends here").
     - `internal/gatecli/counters.go:592-597` (`startInvocation` clears `inFailure`/`inTotals`).
     - `counters.go:688-706` (outcome lines counted while `inTotals`).
     - `farmattempt.go:358` (single `newCounter`, no per-invocation reset).

**Tool calls**
- `grep` of serve.go/update.go for the `opts.After` default, of `counters.go` for `newCounter`/`startInvocation` and `farmattempt.go` for `newCounter`, and of `pair.go` for `startFarmListener`'s spawn: needed whether production sets After, how the farm path counts vstest, and the listener's cwd. None of these were in context.
- `grep` of `counters.go` for `inTotals`/`inFailure`, and `sed` of `pair.go` lines 400-470: needed the vstest block-state sites and the listener spawn's `cmd.Dir`.
- `sed` of `counters.go` lines 660-735: needed how an open summary or failure block counts later lines.

I created no throwaway repositories.
