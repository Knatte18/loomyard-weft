# Card 14 — live-farm-tests

**Create:**
- `internal/farmlive/doc.go`
- `internal/farmlive/testmain_test.go`
- `internal/farmlive/support_test.go`
- `internal/farmlive/update_integration_linux_test.go`
- `internal/farmlive/ownuser_integration_linux_test.go`
- `internal/farmlive/commands_integration_linux_test.go`
- `internal/farmlive/crashreport_integration_linux_test.go`
- `plan:internal/testkit/farmkit#ReleaseOf` -> `func ReleaseOf(t testing.TB, serial uint64, commit string, lym []byte) (lymrelease.Manifest, map[string][]byte)`
- `plan:internal/testkit/farmkit#OfferOf` -> `func OfferOf(t testing.TB, signer ed25519.PrivateKey, manifest lymrelease.Manifest) farmwire.Frame`
- `plan:internal/testkit/farmkit#ReleaseListener` -> `type ReleaseListener struct`
- `plan:internal/testkit/farmkit#ListenForReleases` -> `func ListenForReleases(t testing.TB, machine lymrelease.Machine, configure ...func(*farmlisten.Options)) ReleaseListener`
- `plan:internal/testkit/farmkit#ReleaseListener.Connect` -> `func (l ReleaseListener) Connect(t testing.TB, hello farmwire.Hello) (*farmwire.Conn, <-chan uint64)`
- `plan:internal/testkit/farmkit#ReleaseListener.Disconnect` -> `func (l ReleaseListener) Disconnect(t testing.TB, conn *farmwire.Conn)`
- `plan:internal/testkit/farmkit#AskLease` -> `func AskLease(ctx context.Context, socket string) <-chan AskedLease`
- `plan:internal/testkit/farmkit#AskedLease` -> `type AskedLease struct`
- `plan:internal/testkit/farmkit#OutcomeOf` -> `func OutcomeOf[T any](t testing.TB, outcome <-chan T) T`
- `plan:internal/testkit/farmkit#RefusalReason` -> `func RefusalReason(err error) string`

**Rename:**
- `internal/farmlisten/release_probe_test.go` -> `internal/farmlive/releaseprobe_integration_linux_test.go`
- `internal/farmlisten/installed_contract_test.go` -> `internal/farmlive/installed_contract_test.go`
- `internal/farmserve/testdata/busyspin/main.go` -> `internal/farmlive/testdata/busyspin/main.go`

**Delete:**
- `internal/farmserve/installedrelease_integration_linux_test.go`
- `internal/farmserve/ownrelease_integration_test.go`
- `internal/farmserve/crashreport_integration_linux_test.go`
- `internal/farmserve#TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn`
- `internal/farmserve#TestUpdate`
- `internal/farmserve#updatingFarm`
- `internal/farmserve#releaseMachine`
- `internal/farmserve#holding`
- `internal/farmserve#startUpdatingFarm`
- `internal/farmserve#serveUpdatingFarm`
- `internal/farmserve#lowPortsHandedOut`
- `internal/farmserve#addressBelowEphemeralPorts`
- `internal/farmserve#joinHub`
- `internal/farmserve#handPairing`
- `internal/farmserve#farmOf`
- `internal/farmserve#checkInstalled`
- `internal/farmserve#farmHolding`
- `internal/farmserve#checkRefused`
- `internal/farmserve#checkKeptPrevious`
- `internal/farmserve#checkRuns`
- `internal/farmserve#buildOf`
- `internal/farmserve#buildIDOf`
- `internal/farmserve#checkOversizedResultIsDropped`
- `internal/farmserve_test#killExecutablesUnder`
- `internal/farmlisten_test#releaseListener`
- `internal/farmlisten_test#releaseListener.connect`
- `internal/farmlisten_test#releaseListener.disconnect`
- `internal/farmlisten_test#askedLease`

**Edit:**
- `internal/farmserve_test#TestRunnerMode`
- `internal/farmserve#TestRunSession`
- `internal/farmlisten_test#releaseOf`
- `internal/farmlisten_test#offerOf`
- `internal/farmlisten_test#listenForReleases`
- `internal/farmlisten_test#TestAReleaseOfferShortOfTheProbeInstallsNothing`
- `internal/farmlisten_test#askLease`
- `internal/farmlisten_test#outcomeOf`
- `internal/farmlisten_test#requireRefusal`
- `internal/farmlisten_test#TestSocket`
- `internal/farmlisten_test#TestRunToolchainAdmission`
- `internal/farmlisten_test#grantedLease`
- `internal/farmlisten_test#TestSocketWithAFarm`
- `pattern/PATTERN-lym-release.md`
- `pattern/PATTERN-test-isolation.md`
- `docs/overview.md`

**Uses:**
- `internal/testkit/lymbin#Build`
- `internal/testkit/lymbin#BuildWithLDFlags`
- `internal/testkit/lymbin#StartFarm`
- `internal/testkit/farmkit#ConnectFarm`
- `internal/gateslot#FindWatchdogQuit`
- `lymnet/testkit/netkit#ProbedCommit`
- `lymnet/lymrelease#ReadRelease`
- `lymnet/lymrelease#ReadPin`
- `plan:internal/farmserve#UseLanguages`
- `plan:internal/farmserve#ToolFloors`
- `plan:internal/gateslot#FarmFacts`
- `internal/lymtemp#Dir`

**After:**
- `7-farm-language-facts`
- `9-link-channels`
- `12-farm-server-seams`
- `13-farm-modes`

**Intent:** Give the farm tests that need a real `lym` a home in the root module, since the module's tests build none.
They are the tests that install or push a release, whose `lym` is probed with `quarry probe`, and the tests of what `gaterun` does in a run.
`internal/farmlive` holds tests alone; its `doc.go` says so, and no production code imports it.
Its tests use the farm packages' exported API, `lymbin`, `farmkit` and `netkit`.

`testmain_test.go` and `support_test.go` are untagged support: the hermetic entry point, and the helpers listed under Delete that the moved tests share.
Its `TestMain` also calls `farmserve.UseLanguages(gateslot.FarmFacts(langtable.Shipped()))`, since the own-user flows run the server inside the test process.
`storeOnFarm` is written anew there over `netkit.Pin` and `netkit.Hold`, on a machine whose release directories lie under the install directory;
the farm server's package keeps its own for the test that stays.

Where each moved test goes, and what reads replace the unexported ones:

- `update_integration_linux_test.go` is tier1 and takes `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` and `TestUpdate`, every row included.
  The stored and previous release serials are read through `lymrelease.ReadRelease` and `lymrelease.Verify` under the install directory, and the pin through `lymrelease.ReadPin`.
  The farm's own report replaces the update record.
  The listener reads it from the farm's Hello, once per connection, so a test that looks for a refusal restarts its listener first, on an address below the ephemeral ports.
  It then finds the refused serial among the state's release serials and a release down cause that names the refused release.
  The probe rows of `TestUpdate` gain that restart; the long flow has it already.
  After the repin the state's release serials hold 30 alone, and no release down cause stands.
- `ownuser_integration_linux_test.go` is tier1 and folds `TestAReleaseOfTheServersMachineInstallsOnTheMachineItServes` and the three rows of
  `TestOwnUserFarmInstallsAReleaseAsItsMachineDoes` into one flow test each over `farmserve.Run` in own-user mode.
  Each flow first stores its pairing through a start with the farm user's options, so no test writes that record itself.
  That start runs and ends while nothing listens on the address the pairing names, and the listener is started there only afterwards.
  A farm-user server that met a pushed release would otherwise replace the test process with it.
  The own-user options set the floors and `TempDir`, as `lymtemp.Dir`, and no `Jobs`, since no run is leased and no prebuilt binary is stored.
  The second test's rows then push release 30 from a listener to a server whose build id is another than the release's `lym`,
  since a push of the server's own build is stored without an install:
  - a release whose `lym` passes its probe: `ErrRestart`, and the machine's `lym` is the release's build;
  - a release whose `lym` the machine holds already, with no release recorded: `ErrRestart`, and the machine's release directory then holds serial 30,
    the record an install of a held `lym` leaves out;
  - a release whose `lym` names another commit: the listener's state names the refusal, and the machine's earlier `lym` stays.
- `commands_integration_linux_test.go` is tier1.
  `TestTheCommandsModeRunsTheGatesOwnAttempt` starts the built `lym farm commands` on a run directory of its own, with the request on stdin and the result on descriptor 3.
  It takes from `TestRunnerMode` the rows on the memory guard, the CPU watchdog, the stray file, the process cap and the prebuild,
  and the assertions that the spawn lines name the tier and neither the tree, the command nor the go binary.
  It takes the check that a result too large for a frame ends its run with no result from `TestRunSession`, over `farmkit.ConnectFarm`.
  `killExecutablesUnder` moves with the rows.
- `crashreport_integration_linux_test.go` is tier2 and takes `TestRunnerCopiesTheCrashReportOfACrashedDotnetRuntime` with its `//lym:only upkeep` marker, which marks nothing in the module, over the commands mode.
- `releaseprobe_integration_linux_test.go` is tier1 and keeps `TestAProbedReleaseIsInstalled`.
  The helpers it shares with `internal/farmlisten`'s tests become kit functions: the two release builders, the release listener with its farm end, the lease ask and the wait for a call's outcome.
  `internal/farmlisten`'s old helper names alias them, its release test calls `Connect` and `Disconnect`,
  and its tests that ask for a lease read the outcome's exported `Lease` and `Err`.
  `RefusalReason` returns the reason of a farm refusal, or "" for any other error, and asserts nothing, as a kit may not;
  `requireRefusal` stays in `internal/farmlisten` and judges through it.
  The receiving machine is `netkit.Machine` with `netkit.Pin`, over a `lym` file of its own.
- `installed_contract_test.go` is tier3 and keeps `TestTheInstalledPluginsRecordingMatchesClaudeCode`, which needs `llmkit`.

What stays in `internal/farmserve`:

- `TestRunnerMode` keeps the environment row, less its spawn line assertions, the filter and core limit row, the shared build cache, the failing command's exit code, the closed input, the orphan, the missing go and the request that does not decode.
- `TestRunSession` keeps every other row.
- `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` stays with `storeOnFarm` and `releaseOfScript`: it drives the updater itself over a script and probes no `lym`.

Every check of the rows that stay holds, since no row loses a step it reads.

`PATTERN-lym-release.md` names the new package for the tests that moved, and `PATTERN-test-isolation.md`'s line on the runner mode names `internal/farmlive`.

**ImpactSummary:** Test code alone; the slow release flows leave the farm server's package for one of their own, under the same default time budget.
