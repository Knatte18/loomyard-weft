# Card 7 — farm-rig

**Create:**
- `lymnet/farmserve/rig_test.go`
- `lymnet/farmserve/rig_linux_test.go`
- `plan:lymnet/farmserve#TestRun` -> `func TestRun(t *testing.T)`
- `plan:lymnet/farmserve#pipeDial` -> `func pipeDial(answers map[string][]answer) func(context.Context, string, string) (net.Conn, error)`
- `plan:lymnet/farmserve#awaitHello` -> `func awaitHello(t *testing.T, hellos <-chan farmwire.Hello, done <-chan error) farmwire.Hello`
- `plan:lymnet/farmserve#caller` -> `func caller(token []byte, hellos chan<- farmwire.Hello, holds bool) answer`
- `plan:lymnet/farmserve#options` -> `func options(t *testing.T, installDir string, pairing io.Reader) Options`
- `plan:lymnet/farmserve#waitRecorder` -> `type waitRecorder struct`

**Uses:**
- `lymnet/farmserve/doc.go`

**Edit:**
- `lymnet/farmserve_test#tokenOne`
- `lymnet/farmserve_test#tokenTwo`
- `lymnet/farmserve_test#otherToken`
- `lymnet/farmserve_test#pairingJSON`
- `lymnet/farmserve_test#pairingJSONFromPeer`
- `lymnet/farmserve_test#answer`
- `lymnet/farmserve_test#pipeDial`
- `lymnet/farmserve_test#awaitHello`
- `lymnet/farmserve_test#closes`
- `lymnet/farmserve_test#caller`
- `lymnet/farmserve_test#sendsCandidates`
- `lymnet/farmserve_test#provisions`
- `lymnet/farmserve_test#waitRecorder`
- `lymnet/farmserve_test#options`
- `lymnet/farmserve_test#storeOnly`
- `lymnet/farmserve_test#TestRun`
- `lymnet/farmserve_test#TestDefaultSlots`
- `lymnet/farmserve_test#TestServerReusesItsRAMRoot`
- `lymnet/farmserve_test#TestServerLogsToItsRAMRoot`
- `lymnet/farmserve_test#TestServerTrimsItsCachesBeforeAGrantOverTheirBound`
- `lymnet/farmserve_test#TestServerAnswersBusyWhenATrimLeavesItShortOfFreeSpace`
- `lymnet/farmserve_test#connectWithFlags`
- `lymnet/farmserve_test#awaitPath`
- `lymnet/farmserve_test#restartScript`
- `lymnet/farmserve_test#dpkgRecording`
- `lymnet/farmserve_test#TestLackingPackages`
- `lymnet/farmserve_test#TestProvisionPackages`
- `lymnet/farmserve_test#TestProvisionBounds`
- `lymnet/farmserve_test#TestReadInstalledPackages`
- `lymnet/farmserve_test#TestMissingPackages`
- `lymnet/farmserve#mustDo`
- `lymnet/farmserve#callerPair`
- `lymnet/farmserve#connectionOn`
- `lymnet/farmserve#kitPolicy`
- `lymnet/farmserve#keptOffPolicy`
- `lymnet/farmserve#admitKitPeer`
- `lymnet/farmserve#receiveEach`
- `lymnet/farmserve#awaitDeadline`
- `lymnet/farmserve#awaited`
- `lymnet/farmserve#closedBy`
- `lymnet/farmserve#updaterIn`
- `lymnet/farmserve#updateRequestBody`
- `lymnet/farmserve#sessionDeadline`
- `lymnet/farmserve#plentiful`
- `lymnet/farmserve#atOnce`
- `lymnet/farmserve#commandRequest`
- `lymnet/farmserve#scriptRunner`
- `lymnet/farmserve#startedAs`
- `lymnet/farmserve#readMarker`
- `lymnet/farmserve#waitUntil`
- `lymnet/farmserve#checkGone`
- `lymnet/farmserve#leaseOn`
- `lymnet/farmserve#leaseThrough`
- `lymnet/farmserve#connectedServer`
- `lymnet/farmserve#leaseEnded`
- `lymnet/farmserve#runOn`
- `lymnet/farmserve#outcomeOf`
- `lymnet/farmserve#noTree`
- `lymnet/farmserve#heldSleep`

**Intent:**
Make `lymnet/farmserve`'s connect-and-lease helpers one rig file and its run-lease and polling helpers one `_linux` rig file (D3), ahead of the package's rule, flow and cut cards.

- `lymnet/farmserve/rig_test.go` is a support file of package `farmserve`, `untagged`, with no build constraint.
  It takes the connect-and-lease helpers of `serve_test.go` (`tokenOne` to `storeOnly` above, `waitRecorder` with its methods), of `connection_test.go` (`mustDo` to `receiveEach`) and of `update_test.go` (`awaitDeadline` to `updateRequestBody`).
- Go test files of package `farmserve` and of the external package `farmserve_test` share no helper, and `serve_test.go` is external while `connection_test.go` and `update_test.go` are internal.
  So `serve_test.go` switches its package clause to `farmserve`, dropping its `farmserve.` qualifiers; it uses only exported names of the package, and no package-level declaration of `farmserve` holds the name of a helper it moves.
  `ramroot_integration_linux_test.go`, the one other user of a moved serve helper (`pairingJSON` and `tokenOne`), switches to `farmserve` the same way; it uses no other external-package helper, and its own helpers `connectWithFlags`, `awaitPath` and `restartScript` stay in it.
  `serve_test.go` also reads `dpkgRecording`, a const of `provision_test.go`: the const moves into `rig_test.go`, and `provision_test.go`, which uses no other external-package helper, switches to `farmserve` the same way, its five tests unchanged but for the dropped qualifiers.
  No package-level declaration of `farmserve` holds the name of a test or const of the switched files.
  The tests of the switched files keep their names: `TestServerLogsToItsRAMRoot`, which `pattern/PATTERN-gate-farm.md` cites, is still in `lymnet/farmserve`.
- `lymnet/farmserve/rig_linux_test.go` is a support file of package `farmserve`, `untagged`, built on linux by its suffix like every file using its helpers.
  It takes the run-lease and polling helpers of `runsession_integration_linux_test.go`: `sessionDeadline` and `plentiful` to `heldSleep` above.
  Some are read by other `_linux` files; the rest are run helpers that `TestRunSession`'s file reads today and that sit with them, `outcomeOf` among them, which card 13's socket rows use.
  The session-only helpers (`leasedSession` and its methods, `tarOf`, `strayingSleep`, `ownPID`, `exists` and the two `check…` helpers) stay beside `TestRunSession`.
  `listenersocket_integration_linux_test.go`'s helpers move in card 13, which folds that file.
- `lymnet/farmserve/starthost_test.go` keeps only the farm-mode host it holds today (D3), and a farm server still starts only through `lymnet/testkit/farmstart`.
- A move changes no name and no body, so no caller changes beyond the three package clauses.
- After the card, no `_test.go` file outside the two rig files declares a helper they hold.

Bound: the rig adds no new kind of stand-in and imports no lym package (`PATTERN-network-module`).
No test is added or removed, so the `tier0` run time does not change.

**ImpactSummary:** Test-only inside `lymnet/farmserve`: about fifty helpers move into two rig files and three test files change package clause, names unchanged, no production file or other module changes.
