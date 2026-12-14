```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. Below are the sets each card's changes force outside the card, and the cards that cover them.

**Per change: what reads it, and which cards cover it**

- **Listener stops sending its own `lym` (`hub.update`, card 2).**
  - Readers: `farmlisten/update_test.go` (deleted and replaced by card 2); `farmserve` `TestUpdate`, `startUpdatingFarm` and `joinHub` (cards 2 and 4).
  - Docs and comments: `farmlisten/doc.go:75`, `farmlisten/run.go:53`, `farmlisten/provision.go:141` (card 2); `docs/overview.md:1302` and `docs/gate-farm.md:394` (card 8).
  - The other listener tests run without `FarmBinary` or `Release` (`farmkit.ListenerOptions`): `hubview` gateruns, `farmserve` provision, runsession and handoff, `farmlisten` socket and server, `gatecli` farmrun. Coverage depends on an empty-`FarmBinary` rule card 2 never states (finding 4).
  - Covered in part.
- **Farm refuses every `UpdateRequest` and swaps only to a pushed release (card 4).**
  - Readers: `TestACallerOfAnotherBuildIsGrantedNoRun` and `TestACallerWhoseUpdateTheFarmCannotReceiveIsClosedWhenTheRetrySpanPasses` (card 4); `TestAnUpdateThatArrivesBrokenIsGivenUp`, `TestASecondCaller…` and `TestBeginRefusesWhileTheFarmDrains` (unaffected, since they never reach `swap`).
  - Missed: `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts`, which is on no card (finding 1).
  - Doc comments: `serve.go:60` and `serve.go:153` (card 4), `farmserve/doc.go:41` (card 4), the `update.go` header (card 4), `farmwire/doc.go:111` (card 1), `cmd/lym/farm.go:98` (card 6).
  - Missed: `farmserve/connection.go:273` (the `requestLease` comment) (finding 3).
- **The swap's and `connected`'s new previous-binary rule (cards 3 and 4).**
  - Readers: `checkInstalled` (`update_integration_linux_test.go:169-177`), called from each `TestUpdate` subtest.
  - Card 4 re-plans the probe-refusal, previous-binary and new subtests.
  - Missed: `ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` (`:335`) (finding 2).
- **New `Hello` fields and frames (card 1).** Read by `TestDecodePairing` (seam markers, field names, frame values) and `farmwire/doc.go`. Covered by card 1.
- **`BuildDown` and the `DownReason` order (card 2).** Read by `TestDownReason` (card 2), and by `gatecli/farm.go:688`, `farmssh.go:378` and `farmthrottle.go:359`, which take the string as it comes. Covered.
- **`markDown` cause text (card 2).** Only `TestUpdate:291` asserts it, and card 2 edits that test. Covered.
- **Start script keeps a held release (card 6).**
  - Readers: `TestStartScript`, the only test that runs the script, as card 6 says (card 6).
  - Docs: `pair.go:656` and `pair.go:807` (card 6), `farmStartCmd`'s `Long` at `farmssh.go:517` (card 6), `farmdoc.go:66` (card 6), `docs/gate-farm.md:87-97` (card 8).
  - Missed: the `startFarmOverSSH` doc comment at `farmssh.go:411-414` (finding 3).
- **`runFarmStart` signature (card 7).** Its only caller is `farmssh.go:536`, inside `farmStartCmd`. Covered.
- **`refusedBuild.Serial` (card 3).** Read by the start script's grep of the record and `TestTheUpdateRecordKeepsEachRefusedBuildWithinItsBound`. Unaffected.
- **`updater` gains a store (card 3).** Built at `serve.go:345` (card 3), in `updaterIn` (card 3), and in the struct literal of `TestACallerOfAnotherBuildIsGrantedNoRun` (card 4 moves it to `updaterIn`). Covered.

**Findings**

1. **BLOCKING · consistency · card 4 (`internal/farmserve#updater.swap`, `updater.receive`).**
   - Card 4 changes the swap and the update's last chunk, and `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` reads both, but no card lists that test.
   - The test begins the update through `u.begin` directly, so no `incomingRelease` is attached. Card 4 gives such an update up at its last chunk, and with no release running it no longer keeps its own binary as previous. Either way the rename failure the test drives, and the retry close it awaits, never happen.
   - Evidence: `internal/farmserve/update_integration_linux_test.go:193-264` and `internal/farmserve/update.go:398-409`.
2. **MEDIUM · consistency · card 4 (`internal/farmserve#TestUpdate`).**
   - Under card 2, the first subtest's first listener holds a release of `own`, which is the same build as `bin`.
   - Under card 4 the farm stores that release (the migration store), the swap to `dirty` keeps the old binary as `lymfarm.previous`, and `connected` keeps it.
   - `checkInstalled(t, installed, dirtyBuild)` then waits forever for the previous binary's removal. Card 4 re-plans the other subtests but not this one.
   - Evidence: `internal/farmserve/update_integration_linux_test.go:275-336` and `:169-177`.
3. **LOW · consistency · `internal/gatecli/farmssh.go` (`startFarmOverSSH`) and `internal/farmserve/connection.go:273` (`requestLease`).**
   - Two doc comments describe the old behaviour and no card lists them. Cards 4 and 6 revise the sibling docs and miss these.
   - `startFarmOverSSH` says "The script first installs this hub's farm server from the listener when the installed one is of another build".
   - `requestLease` says a caller of another build is refused at once.
   - Evidence: `internal/gatecli/farmssh.go:411-414` and `internal/farmserve/connection.go:273`.
4. **LOW · consistency · card 2 (`internal/farmlisten#hub.update`).**
   - Card 2 never says what `report` does when `FarmBinary` is empty or `Options.Release` is nil.
   - The tests in other packages run listeners built by `farmkit.ListenerOptions`, which set neither, against real farms that card 4 makes releases-aware.
   - If `report` runs with no `own` build, step 6 sets `BuildDown` and every such hub reads as down.
   - Fix: state that an empty `FarmBinary` skips `report` and returns false, as `update` does today.
   - Evidence: `internal/testkit/farmkit/farmkit.go:74-83` and `internal/farmlisten/update.go:26-28`.

No throwaway repositories were created.

Tool calls:
1. A repo-wide grep of old-behaviour strings ("another build", `lymfarm.previous`, the refusal texts): the manifest held no search for readers outside the files read.
2. A grep of `runFarmStart` callers, the `startFarmOverSSH` doc span, the test-isolation kit list, `DownReason` consumers and `docs/gate-farm.md` farm-start lines: needed for the callers and docs one hop beyond the manifest.
