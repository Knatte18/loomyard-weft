# Card 5 — gaterun-guards

**Rename:**
- `internal/gatecli/watchdog.go` -> `internal/gaterun/watchdog.go`
- `internal/gatecli/memoryguard.go` -> `internal/gaterun/memoryguard.go`
- `internal/gatecli/processcap.go` -> `internal/gaterun/processcap.go`
- `internal/gatecli/watchdog_test.go` -> `internal/gaterun/watchdog_test.go`
- `internal/gatecli/memoryguard_test.go` -> `internal/gaterun/memoryguard_test.go`
- `internal/gatecli/processcap_test.go` -> `internal/gaterun/processcap_test.go`

**Create:**
- `internal/gaterun/testmain_test.go`
- `plan:internal/gaterun#Command` -> `type Command struct`
- `plan:internal/gaterun#Guards` -> `type Guards struct`
- `plan:internal/gaterun#Outcome` -> `type Outcome struct`
- `plan:internal/gaterun#Stops` -> `type Stops struct`
- `plan:internal/gaterun#GuardKill` -> `type GuardKill struct`
- `plan:internal/gaterun#RunCommand` -> `func RunCommand(ctx context.Context, command Command, guards Guards) Outcome`
- `plan:internal/gaterun#WatchdogApplies` -> `func WatchdogApplies(window time.Duration, flags []string, enclosing string, isAncestor func(pid int) bool) (bool, string)`
- `plan:internal/gaterun#MemoryGuardApplies` -> `func MemoryGuardApplies(limit int64, enclosing string, isAncestor func(pid int) bool) (bool, string)`
- `plan:internal/gaterun#TierMemoryCapLine` -> `func TierMemoryCapLine(tier string, memoryMB int) string`
- `plan:internal/gaterun#CarriedCapKillLine` -> `func CarriedCapKillLine(what, ownCapKey, sessionCapKey string) string`
- `plan:internal/gaterun#TierMemoryCapRefusal` -> `func TierMemoryCapRefusal(tier string, memoryMB int, dir string, err error) string`
- `plan:internal/gaterun#ScopeStartRefusal` -> `func ScopeStartRefusal(what, dir string, err error) string`
- `plan:internal/gaterun#EnclosingGateEnv` -> `const EnclosingGateEnv = "LYM_GATE_TEST_PID"`
- `plan:internal/gaterun#DefaultSamplePeriod` -> `const DefaultSamplePeriod = 5 * time.Second`
- `plan:internal/gaterun#ConfigModule` -> `const ConfigModule = "gate"`
- `plan:internal/gaterun#BusyQuitSecKey` -> `const BusyQuitSecKey = "busy_quit_sec"`
- `plan:internal/gaterun#MemoryQuitMBKey` -> `const MemoryQuitMBKey = "memory_quit_mb"`
- `plan:internal/gaterun#TiersKey` -> `const TiersKey = "tiers"`
- `plan:internal/gaterun#TierMemoryMBLeaf` -> `const TierMemoryMBLeaf = "memory_mb"`
- `plan:internal/gaterun#keyName` -> `func keyName(path string) string`
- `plan:internal/gaterun#tierKeyName` -> `func tierKeyName(tier, leaf string) string`
- `plan:internal/gaterun#printLine` -> `func printLine(w io.Writer, line string)`
- `plan:internal/gateslot#RoleClause` -> `const RoleClause = "; a session that is not the prime takes none of these steps; it reports status: FAILED and the orch runs them"`
- `plan:internal/gaterun#TestStops` -> `func TestStops(t *testing.T)`
- `plan:internal/gaterun#TestMemoryCapLines` -> `func TestMemoryCapLines(t *testing.T)`

**Delete:**
- `internal/gatecli#runStops`
- `internal/gatecli#runStops.memoryLines`
- `internal/gatecli#runStops.slicePressureOnly`
- `internal/gatecli#runStops.stopped`
- `internal/gatecli#tierMemoryCapLine`
- `internal/gatecli#carriedCapKillLine`
- `internal/gatecli#tierMemoryCapRefusal`
- `internal/gatecli#scopeStartRefusal`
- `internal/gatecli#TestTierMemoryCapLine`
- `internal/gatecli#TestRunStopsSlicePressureOnly`

**Edit:**
- `internal/gatecli#testRequest`
- `internal/gatecli#runInvocations`
- `internal/gatecli#runTierCommands`
- `internal/gatecli#execution.runBuild`
- `internal/gatecli#runTest`
- `internal/gatecli#configModule`
- `internal/gatecli#busyQuitSecKey`
- `internal/gatecli#memoryQuitMBKey`
- `internal/gatecli#tiersKey`
- `internal/gatecli#tierMemoryMBLeaf`
- `internal/gatecli#roleClause`
- `internal/gateslot#roleClause`
- `internal/gatecli#TestRunTierProcessCap`
- `internal/gatecli#TestRunTierMemoryGuard`
- `internal/gatecli#TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap`
- `internal/gatecli/doc.go`
- `internal/gaterun/doc.go`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `internal/gateslot/doc.go`

**Intent:** Move D1's CPU watchdog, memory guard, process cap and tier memory cap lines into `internal/gaterun`, behind one call that runs a rendered command under them.
Run `git mv` on the three source files and their three test files first; they keep their unexported types, seams and tests.
Then cut the guarded run of one command out of `runInvocations` into `RunCommand`:
`Command` holds the tier's label, the rendered shell line, its run directory, its environment, the writer its stdout and stderr go to, and its memory limit in bytes and in MB.
`Guards` holds the pipe wait delay, the niceness, the sample period, the busy window and whether the watchdog applies, the memory quit and whether the guard applies, and the stderr the guards' lines go to.
It also holds two exported seams, `ProcessCap func(ctx context.Context, marker string) string` and `MemoryGuard func(ctx context.Context, pid int) []GuardKill`, each the run of one guard over the command;
a nil seam means the production guard, `newProcessCap(marker, period).run` and `newMemoryGuard(limit, stderr).run`, as `testRequest`'s two seam fields meant before.
`RunCommand` starts the shell through `NewShellChild` and `RunTiedChild`, runs the process cap over the run marker it reads from the command's environment, the memory guard and the watchdog exactly as `runInvocations` did, and returns `Outcome`:
whether the shell started, the wait error, and `Stops`.
`Stops` is `runStops` with exported fields `ProcessCap`, `GuardKills` and `MemoryCap` and its three methods exported, and `GuardKill` is `guardKill` with its fields exported as `Line` and `SlicePressure`, so a caller outside `gaterun` can build a kill.
A kill at the command's cap sets `MemoryCap` to `TierMemoryCapLine`; a kill at the carried session cap sets it to `CarriedCapKillLine`.
The four line and refusal helpers move from `tierrun.go` with their text unchanged and become the exported names above.
`CarriedCapKillLine` takes the session's cap key as `sessionCapKey`, so `gaterun` does not import `internal/reedengine`;
`runInvocations` and `execution.runBuild`, whose call `carriedCapKillLine("the build", "")` becomes `CarriedCapKillLine("the build", "", ...)`, pass `configengine.KeyName(reedengine.ConfigSpec().Name, reedengine.PaneMemoryMaxKey)`.
The lines' way forward keeps its closing role clause through `gateslot.RoleClause`, which holds the text both `gateslot`'s and `gatecli`'s `roleClause` spell today;
each of those two becomes `= gateslot.RoleClause`, so no third literal is spelled.
`watchdogApplies`, `memoryGuardApplies`, `enclosingGateEnv` and `defaultSamplePeriod` become the exported names above.
`gaterun` renders the gate keys its lines cite through its own `keyName` and `tierKeyName`, over `configengine.KeyName(ConfigModule, ...)` and the exported key constants, and writes a line through its own `printLine`, the moved files' callers of `gatecli`'s helpers of those names.
`gatecli`'s `configModule`, `busyQuitSecKey`, `memoryQuitMBKey`, `tiersKey` and `tierMemoryMBLeaf` become those constants, `enclosingGateEnv` and `defaultSamplePeriod` are declared in `gatecli` as `gaterun.EnclosingGateEnv` and `gaterun.DefaultSamplePeriod`, so no literal is spelled twice and `gatecli`'s other users and tests keep their names.
`runInvocations` keeps the rendering, the test-target narrowing, the vstest results directory and the counter; per invocation it builds a `Command` and calls `RunCommand`, maps the outcome's wait error through `tierExitCodeOf`, and keeps its refusals for a command that did not start, now worded by `ScopeStartRefusal` and `TierMemoryCapRefusal`.
`runTierCommands` reads `gaterun.Stops`.
`execution.runBuild` uses `ScopeStartRefusal`.
`runTest` calls `WatchdogApplies` and `MemoryGuardApplies`.
`testRequest`'s `processCapFor` and `memoryGuardFor` take the two seam types of `Guards` and fill them; its other fields fill `Guards`' plain fields.
Every message keeps its text, so no exact-string assertion changes.
`cmd/lym#unboundedWaitFiles` and `PATTERN-daemon-wakeups.md` name `internal/gaterun/watchdog.go` and `internal/gaterun/memoryguard.go` in place of the `gatecli` paths.
`gatecli`'s doc.go `# CPU watchdog`, `# Memory guard` and `# Process cap` sections name `gaterun` as their home, and `gaterun`'s doc gains them and `RunCommand`.

Tests: `internal/gaterun/testmain_test.go` is a support file, `untagged`, whose `TestMain` calls `gitkit.HermeticGitEnv` and `tmuxkit.Main` (`PATTERN-test-isolation`).
`TestRunTierProcessCap` and `TestRunTierMemoryGuard` stay in `gatecli` with their rows, which pin the tier result's mapping of the stops:
exit 1 for a command that exited 0 under a tripped cap or a guard kill, `processCapped`, `memoryStopped`, the slice-pressure rerun decision, the unfinished-tests line naming `TestHog`, and the lines in causes, stderr and log.
Their seams now script the run functions `Guards` takes, so each guard trips without a runaway as before.
The scripted `ProcessCap` returns a literal cap line once the command's marker is seen, and the row asserts that line in causes and stderr.
The scripted `MemoryGuard` returns `GuardKill` values whose lines are literals declared in `tierrun_test.go`,
and writes each line to the request's stderr, as the production guard writes its line to `Guards`' stderr.
The two tests thus reference none of `processCapLine`, `memoryGuardLine`, `testRunFlagPrefix`, `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter`, `testBinaryPath` or `testBinaryPID`,
which move to `gaterun` unexported with the moved test files.
The guards' own sampling, kills and printed lines stay covered by the moved `TestProcessCap` and `TestMemoryGuard`.
`TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap` builds its expected line with `gaterun.TierMemoryCapLine`.
`TestStops`, tier0, takes `TestRunStopsSlicePressureOnly`'s rows against `Stops`, and `TestMemoryCapLines`, tier0, takes `TestTierMemoryCapLine`'s.
Together they add nothing to one tier0 run beyond the shells the existing tests already ran.

**ImpactSummary:** Moves three guard files and four line helpers into gaterun and puts one exported call under runInvocations; gatecli keeps its names through constants, message text is unchanged, and two line tests move with their rows.
