# Card 8 — farmwire-move

**Rename:**
- `internal/farmwire/conn.go` -> `lymnet/farmwire/conn.go`
- `internal/farmwire/conn_test.go` -> `lymnet/farmwire/conn_test.go`
- `internal/farmwire/dependency.go` -> `lymnet/farmlang/layout.go`
- `internal/farmwire/dependency_test.go` -> `lymnet/farmlang/layout_test.go`
- `internal/farmwire/doc.go` -> `lymnet/farmwire/doc.go`
- `internal/farmwire/export_test.go` -> `lymnet/farmlang/export_test.go`
- `internal/farmwire/heartbeat.go` -> `lymnet/farmwire/heartbeat.go`
- `internal/farmwire/messages.go` -> `lymnet/farmwire/messages.go`
- `internal/farmwire/mux.go` -> `lymnet/farmwire/mux.go`
- `internal/farmwire/pairing.go` -> `lymnet/farmwire/pairing.go`
- `internal/farmwire/pairing_test.go` -> `lymnet/farmwire/pairing_test.go`
- `internal/farmwire/proof.go` -> `lymnet/farmwire/proof.go`
- `internal/farmwire/proof_test.go` -> `lymnet/farmwire/proof_test.go`
- `internal/farmwire/provision.go` -> `lymnet/farmwire/provision.go`
- `internal/farmwire/runmessages.go` -> `lymnet/farmwire/runmessages.go`
- `internal/farmwire/runwriter.go` -> `lymnet/farmwire/runwriter.go`
- `internal/farmwire/testmain_test.go` -> `lymnet/farmwire/testmain_test.go`

**Create:**
- `lymnet/farmwire/dependency.go`
- `lymnet/farmlang/testmain_test.go`
- `cmd/lym/farmroute_enforcement_test.go`
- `plan:cmd/lym#TestFarmRunRoute` -> `func TestFarmRunRoute(t *testing.T)`

**Delete:**
- `internal/farmwire/route_enforcement_test.go`

**Edit:**
- `internal/gateslot#InheritEnv`
- `internal/gateslot/chooser.go`
- `internal/gateslot/farmlease.go`
- `internal/gatecli/counterkinds.go`
- `internal/gatecli/farm.go`
- `internal/gatecli/farmattempt.go`
- `internal/gatecli/farmchoice.go`
- `internal/gatecli/farmresults.go`
- `internal/gatecli/farmroute.go`
- `internal/gatecli/farmssh.go`
- `internal/gatecli/farmthrottle.go`
- `internal/gatecli/nextest.go`
- `internal/gatecli/run.go`
- `internal/gatecli/tierrun.go`
- `internal/farmlisten/accept.go`
- `internal/farmlisten/bootstrap.go`
- `internal/farmlisten/cargolock.go`
- `internal/farmlisten/dependencies.go`
- `internal/farmlisten/forward.go`
- `internal/farmlisten/language.go`
- `internal/farmlisten/node.go`
- `internal/farmlisten/npmlock.go`
- `internal/farmlisten/provision.go`
- `internal/farmlisten/relay.go`
- `internal/farmlisten/release.go`
- `internal/farmlisten/repin.go`
- `internal/farmlisten/run.go`
- `internal/farmlisten/rust.go`
- `internal/farmlisten/socket.go`
- `internal/farmlisten/state.go`
- `internal/farmlisten/update.go`
- `internal/farmlisten/uvlock.go`
- `internal/farmserve/connection.go`
- `internal/farmserve/dependencies.go`
- `internal/farmserve/dial.go`
- `internal/farmserve/entry.go`
- `internal/farmserve/golang.go`
- `internal/farmserve/handoff.go`
- `internal/farmserve/language.go`
- `internal/farmserve/launch.go`
- `internal/farmserve/link.go`
- `internal/farmserve/namespace_linux.go`
- `internal/farmserve/node.go`
- `internal/farmserve/offer.go`
- `internal/farmserve/ownuser.go`
- `internal/farmserve/ownuser_linux.go`
- `internal/farmserve/pairings.go`
- `internal/farmserve/peers.go`
- `internal/farmserve/probe.go`
- `internal/farmserve/provision.go`
- `internal/farmserve/push.go`
- `internal/farmserve/python.go`
- `internal/farmserve/release.go`
- `internal/farmserve/restart_linux.go`
- `internal/farmserve/runner.go`
- `internal/farmserve/runsession.go`
- `internal/farmserve/rust.go`
- `internal/farmserve/scheduler.go`
- `internal/farmserve/serve.go`
- `internal/farmserve/spool.go`
- `internal/farmserve/treestore.go`
- `internal/farmserve/update.go`
- `internal/farmserve#tarballFiles`
- `lymnet/farmlang/farmlang.go`
- `internal/testkit/farmkit/farmkit.go`
- `internal/testkit/farmkit/receive.go`
- `cmd/lym/farm.go`
- `cmd/lym/farmownuser.go`
- `cmd/lym#unboundedWaitFiles`
- `internal/langtable_test#literalExemptions`
- `pattern/PATTERN-gate-farm.md`
- `pattern/PATTERN-daemon-wakeups.md`
- `pattern/PATTERN-language-table.md`
- `pattern/PATTERN-sole-parsers.md`
- `docs/overview.md`
- `docs/languages.md`

**Uses:**
- `internal/gatecli/doc.go`

**After:**
- `7-farm-language-facts`

**Intent:** Move the protocol into the network layer as `lymnet/farmwire`, and the dependency layouts, which turn on a farm kind, into the farm layer's `lymnet/farmlang`.

The split of `dependency.go`:

- The renamed file, now `lymnet/farmlang/layout.go`, keeps `DependencyLayout`, its registry and methods, `LayoutOf` and every file-name function and constant of the
  Go module, NuGet, wheel, npm and cargo roots.
  Its registry is keyed by `farmlang.DependencyKind`.
- The new `lymnet/farmwire/dependency.go` holds what messages carry: `Language`, `LanguageGo`, `Toolchain`, `Dependency` and `Dependency.LanguageIn`.
- `farmlang` imports `farmwire`; `farmwire` imports the standard library only, so the network layer stays clear of the farm layer.

The renamed `lymnet/farmwire/doc.go` describes no farm-layer type.
Its sentences from the one on the `DependencyLayout` of the language's dependency kind through the one that names `NPMTarballVersion` become one sentence:
the farm layer owns how the dependency file root lays out each kind's files.
`lymnet/farmlang`'s package doc comment takes over what they say of each root's layout.
The doc comment of `Dependency` in the new `lymnet/farmwire/dependency.go` names no farm-layer function either.

`runmessages.go` drops its `langtable` import.
It declares `ResultsJUnit = "junit"`, which `AsksForJUnitFile` compares with,
`GateSlotEnv = "LYM_GATE_SLOT"` and `GateProcessEnv = "LYM_GATE_TEST_PID"`, the two variables of a run that a gate call reads too.
`gateslot.InheritEnv` becomes `farmwire.GateSlotEnv`, so that name has one declaration.
`TestFarmRunRoute` below holds the two others to lym's own spellings.
`FrameType`'s doc comment says that the types from 64 up are left to the consumers of a link, which the protocol never numbers itself.

Every importer of `internal/farmwire` changes its import path, and the farm packages take the layout names from `farmlang`.
Until later cards key their registries by the farm layer's kinds, `internal/farmserve` and `internal/farmlisten` pass `farmlang.DependencyKind(kind.String())` to `LayoutOf`.
The `farmserve` test helper `tarballFiles` converts its kind the same way, until card 12 keys it by `farmlang`'s constant.
`grep -rl '"github.com/Knatte18/loomyard/internal/farmwire"' --include=*.go .` lists the importers.
The production ones are the files above.
In the test files of `internal/farmserve`, `internal/farmlisten`, `internal/testkit/farmkit`, `internal/gatecli`, `internal/gateslot` and `internal/hubview` the import lines and the layout qualifiers alone change, save in `tarballFiles`;
`tarballFiles` is the one test member a target names, since `edit-test-file` admits no test file and no other test member changes.

The moved tests take `lymnet/testkit/tiercheck` and `lymnet/testkit/testmain` in place of `tiergate` and `tmuxkit`.
`pairing_test.go`'s `//lym:seam` lines name `lymnet/farmwire#<Type>`.
`layout_test.go` keeps its tables and takes its kinds from `farmlang.DependencyKinds()`; it is the test that fails when the layout registry lacks a kind.
`lymnet/farmlang/testmain_test.go` is untagged support that calls `testmain.Main`.

`cmd/lym/farmroute_enforcement_test.go` (tier0) takes over `TestFarmRunRoute`, the one test of the deleted file, with its `//lym:guard` marker, since the module's tests can import neither `scankit` nor lym.
`scankit.ImportGraph` reads the root module alone, so the test walks `scankit.SourceRoots("tools")` and fails on a production file that imports `lymnet/farmwire` outside its allowed list.
The list is a `scankit.Allowlist` keyed by directory, so an entry no importer needs fails too:
`cmd/lym/`, `internal/gatecli/`, `internal/gateslot/`, `internal/farmlisten/`, `internal/farmserve/`, `internal/testkit/farmkit/` and `lymnet/farmlang/`.
It keeps its two checks of `farmserve.DefaultMountSteps()`,
and gains two assertions: `farmwire.ResultsJUnit` equals `langtable.ResultsJUnit.String()`, and `farmwire.GateProcessEnv` equals `gaterun.EnclosingGateEnv`.
The peer service's admission is no part of this list.
The walk shares `scankit`'s parses with the package's other guards, so a tier0 run grows by under 0.2 seconds.

The path entries follow the files: `lymnet/farmwire/heartbeat.go` in `unboundedWaitFiles` and `PATTERN-daemon-wakeups.md`,
`lymnet/farmlang/layout.go` in `literalExemptions`, `PATTERN-language-table.md` and `docs/languages.md`,
`lymnet/farmwire` in `PATTERN-sole-parsers.md` and `docs/overview.md`, and `TestFarmRunRoute` in `cmd/lym` in `PATTERN-gate-farm.md`.

The seam test's structs move with it, so `lymnet/farmwire_test`'s `TestDecodePairing` still covers them.

**ImpactSummary:** Every importer of the protocol changes one import path; no message, frame or value changes, so no protocol version moves.
