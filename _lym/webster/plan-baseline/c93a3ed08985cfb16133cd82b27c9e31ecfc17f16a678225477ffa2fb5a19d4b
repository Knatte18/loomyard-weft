# Card 14 — deploy-installs-lymfarm

**Create:**
- `tools/deploy#buildProgram`
- `tools/deploy#programs`
- `tools/deploy#buildCommand`
- `tools/deploy#installPrograms`
- `tools/deploy#TestInstallPrograms_WritesTheFarmFirstAndStopsOnAFailedBuild`
- `tools/deploy#TestBuildCommand_FarmIsStatic`

**Edit:**
- `tools/deploy/main.go`

**Uses:**
- `tools/deploy#installBinary`
- `tools/deploy#binaryName`
- `tools/deploy#repoRoot`
- `internal/selfexec#FarmBinaryName`

**Intent:** Build and install `lymfarm` beside `lym` in the same deploy step, so both come from one build (D1).
`buildProgram` names a main package, its installed file name and its `CGO_ENABLED` value.
`programs` returns `lymfarm` first, `./cmd/lymfarm` with `CGO_ENABLED=0` so it is static and needs no glibc on Septim, then `lym`, `./cmd/lym` with `CGO_ENABLED=1` for quarry's tree-sitter grammars, as today.
`buildCommand` is the one `go build` both use: `-o out`, the ldflags, the package, in root, with the program's `CGO_ENABLED` appended to the environment.
`installPrograms` installs each program in order through `installBinary` into the destination directory and stops at the first failed build, so `lymfarm` is written before `lym` and an installed `lym` never finds an older `lymfarm` beside it.
`run` in `main.go` calls `installPrograms` over `programs` with a build function that runs `buildCommand`; its lines name each program.
`main.go`'s package comment says the deploy builds and installs both binaries, `lymfarm` first.
`binaryName` keeps naming `lym`; the farm's file name comes from `selfexec.FarmBinaryName`.

Tests: `TestInstallPrograms_WritesTheFarmFirstAndStopsOnAFailedBuild`, tier0, in `main_test.go` with a build function that writes a file per program:
the programs `programs` returns install `lymfarm` then `lym`, with `CGO_ENABLED` 0 and 1, and a failing `lymfarm` build returns its error and leaves `lym` unbuilt and the destination untouched.
It adds under 0.1 s to one tier0 run.
`TestBuildCommand_FarmIsStatic`, tier1, in a new test file of its own, since `main_test.go`'s header says its tests spawn no `go build`:
it runs `buildCommand` for the farm program into a temp directory and reads `CGO_ENABLED=0` from the binary's build settings through `debug/buildinfo`, as D1's acceptance criterion asks.

**ImpactSummary:** The deploy's run builds two binaries through one helper; plugin sync, the dirty and pushed gates and the PATH warnings are unchanged.
