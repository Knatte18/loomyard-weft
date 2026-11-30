```yaml
lens: code-tests
outcome: reported
```

Task: lens `code-tests`, finding the test row that would fail for each behaviour the diff adds or changes.

**Behaviour → pinning test**

| Behaviour | Test |
|---|---|
| `lymdirs` constants | values only |
| `RoleFarmListener` spared by the subject pass | `TestEndSubject_…` record 62 |
| `gate.farm.*` decode, refusal, classification | `TestLoadConfig`, `TestModules_EveryTemplateKeyClassified` |
| moved child, watchdog, guard, process cap, prebuild | moved tests and existing tier tests |
| `Stops`, tier cap line | `TestStops`, `TestMemoryCapLines` |
| session cap key passed to the carried-cap line | none (F12) |
| stray line and the check folded into `runTierChecked` (deleted rows included) | `TestStrayLine`, `TestRunTierStrayFiles`, `TestRunGreenAware…`; no loosening |
| executor seam | `TestExecutionRunsTheAttemptThroughTheExecutor` |
| proofs, session keys, wrong token, reflection, silent peer | `TestProof`, `TestHandshake` |
| handshake ends on context cancel | none (F9) |
| frame bytes, MAC, replay, caps, silence, heartbeat consumed | `TestConn` |
| heartbeat skipped after a send; 5 s / 15 s defaults | none (F7) |
| frame type wire values | only RunData (F3) |
| `Mux`, `DecodePairing`, JSON field names | `TestMux`, `TestDecodePairing` |
| `ResolveFarmBinary` | `TestResolveFarmBinary` |
| server lock, pid file, pairing refusals, store, dial, backoff | `TestRun` (farmserve), tier1 server test |
| candidate list from the caller, used in memory | tier1 moved-listener test |
| candidate list persisted; empty list ignored | none (F4) |
| immediate redial once 1 s has passed | none (F6) |
| `lymfarm` exit 3 and exit 2 | tier1 server test |
| `lymfarm` exit 1; SIGINT/SIGTERM shutdown | none (F5) |
| listener bind cause, lock, failed proof, record, replace, drop | `TestRun` (farmlisten) |
| non-Hello first frame closed; state file owner-only | none (F8) |
| `listen` refusals, auth, bad MAC, reflection | `TestFarmListenAuthenticatesTheFarm` |
| status: stopped listener shows `live: false` and no farms | none (F10) |
| token create/reuse, address pick and write, kept binary, restart on a new address | `TestEnsureFarmToken`, `TestPickListenAddress`, `TestWriteListenAddress`, `TestFarmPair` |
| `pair` prints the command with this hub's values | none (F2) |
| shortcut's real target | none (F1) |
| corrupt token file or stored pairing refused | none (F11) |
| install program and start script | `TestStartScriptInstallsAndStartsTheServer` |
| deploy order, failed build, static farm binary | `TestInstallPrograms_…`, `TestBuildCommand_FarmIsStatic` |

**Findings**

- **F1, MEDIUM, design.** `internal/gatecli/pair.go:387-389`: no test checks what the shortcut is given. `TestRenderPairCommand` checks only the `$target = '…'` variable and `$shortcut.Save()`, not `TargetPath` or `Arguments = $target.Substring(4)`. A wrong offset or a dropped line passes, although D2's acceptance criterion is about the shortcut target. Evidence: `internal/gatecli/farm_test.go`, `TestRenderPairCommand`.
- **F2, MEDIUM, design.** `internal/gatecli/pair.go:191-199`: nothing asserts that `lym gate farm pair` prints the command. `TestFarmPair` reads only the envelope's `listen`. Deleting the `Fprintf`, or rendering the wrong token, digest, port, hub name or install directory, passes every test. Evidence: `internal/gatecli/pair_integration_linux_test.go`, the `pair` closure.
- **F3, MEDIUM, design.** `internal/farmwire/messages.go:18-26`: the frozen wire values of the frame types are unpinned. The fixed-bytes rows hold only `06` (RunData). Renumbering `FrameHello`, `FrameCandidates`, `FrameHeartbeat`, `FrameUpdateRequest`, `FrameUpdateChunk` or `FrameRunEnd` passes every test, since both ends share the constants. D7's frozen part includes the update frames' shape. Evidence: `conn_test.go`, `pairing_test.go`.
- **F4, MEDIUM, design.** `internal/farmserve/dial.go:137-150`: no test shows that a received candidate list is stored, so removing `storePairing` passes and a restarted server dials the stale addresses. The branch that ignores an empty or malformed list is also untested. `farmserve/serve_test.go` never sends `FrameCandidates`, and the tier1 moved-listener test only observes the in-memory update.
- **F5, LOW, design.** `cmd/lymfarm/main.go:49,67`: card 12's "any other error exits 1" and the clean end on SIGINT/SIGTERM have no row. The tests end servers with SIGKILL or never signal them. Evidence: `farmlisten/server_linux_test.go`, `lymbin/farm_linux.go`.
- **F6, LOW, design.** `internal/farmserve/dial.go:62`: the injected `Now` never advances, so no row covers redialling at once when 1 s or more has passed. Always waiting the full floor would pass. Evidence: `farmserve/serve_test.go`, `options`.
- **F7, LOW, design.** `internal/farmwire/heartbeat.go:23,35`: no row shows that a period with a sent frame emits no heartbeat, and nothing pins D3's 5 s and 15 s in `DefaultTiming`. Evidence: `conn_test.go`.
- **F8, LOW, design.** `internal/farmlisten/accept.go:102`: no row shows that an authenticated peer whose first frame is not Hello is closed and not recorded. Card 13's "readable by its owner alone" state record also has no mode assertion. Evidence: `farmlisten/run_test.go`.
- **F9, LOW, design.** `internal/farmwire/conn.go:133-142`: the documented "returns ctx's error when ctx ends" path, which has its own drain loop, has no row. Listener and server shutdown during a handshake depend on it. Evidence: `conn_test.go`, `TestHandshake`.
- **F10, LOW, design.** `internal/gatecli/farm.go:210-231`: no row shows that a listener that exited, leaving no bind cause, reads `live: false` with no farms. The only `live: false` assertion comes through `BindCause`. Evidence: `farm_integration_linux_test.go`.
- **F11, LOW, design.** `internal/gatecli/pair.go:204-206`, `internal/gatecli/farm.go:108-111`, `internal/farmserve/pairings.go` (`loadPairings`): the refusals for a corrupt token file (both verbs, with their way forward) and for a corrupt stored pairing have no row. Evidence: `TestEnsureFarmToken`, the farm integration refusals, `farmserve` `TestRun`.
- **F12, LOW, design.** `internal/gaterun/command.go` (`SessionCapKey`, used by `CarriedCapKillLine`), set in `gatecli/tierrun.go` and `build.go`: the key name is now passed in by the callers, and no test asserts that the carried-cap line names it. An unset field passes, leaving "after an edit of " with no key. Evidence: `tierrun_memorycap_linux_test.go:119-120` asserts other substrings only.

Noted outside this lens: the `pairSeams` fields appear to be set by no test, since `TestFarmPair` drives the built binary.

**Tool calls**
1. Read `strayfiles_integration_test.go` and `TestRunGreenAware…`: needed to check that the deleted stray-file rows are still held, and the manifest had only their diff.
2. Searched cap-key assertions and `configreg` classification (the status-test glob matched nothing): these tests were outside the diff.
3. Searched `memory_max` assertions, `configreg_test.go:226-232` and status callers: needed to confirm the F12 and classification coverage.
