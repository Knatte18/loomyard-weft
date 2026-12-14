```yaml
lens: repo-invariants
outcome: reported
```

repo-invariants lens: per card, whether the card keeps or breaks test seams, doc text and card-order gates.

**Per-card list**

- **Card 1** (release-wire-names)
  - Test seams: held. The new message types, Hello's new fields and the frame values are covered by `TestDecodePairing`'s seam markers, FieldNames rows and FrameTypeValues rows, which card 1 itself edits.
  - Doc text: `internal/farmwire/doc.go` is listed (the handler covers the Extends-versus-Edit question). The `lymdirs` doc is in Uses.
  - Card order: held.
- **Card 2** (listener-reports-and-pushes)
  - Test seams: held. No reflective seam test covers `farmlisten.Farm`, `State` or `Paths`. The new test sits in an existing tier0 file.
  - Doc text: held for `farmlisten/doc.go:75`, `provision.go:141` (`hub.provision`), `run.go:53` (`Options.FarmBinary`) and `docs/overview.md:1302`, which card 8 takes.
  - Card order: held. The farm has no `Releases` yet, so `TestUpdate` takes the old frames from release-holding listeners.
- **Card 3** (farm-pin-and-records)
  - Test seams: held. `updateRecord`/`refusedBuild` have no seam test, and `TestFarmReleaseRecords` is tier0.
  - Doc text: held. The `# Release` section is added to `farmserve/doc.go`.
  - Card order: held. No release is stored in this window, so `restorePrevious` and `connected` behave as today.
- **Card 4** (farm-takes-pushed-release)
  - Test seams: held.
  - Doc text: held for `serve.go:153` (`Run`), `connection.go:148` (`requestUpdate`) and `farmserve/doc.go:41-60` (`# Update`). **Broken** for `connection.go:273`.
  - Card order: **broken** (two existing tests, F1 and F2).
- **Card 5** (farm-offers-release)
  - Test seams: held. The test is tier1.
  - Doc text: held.
  - Card order: **broken**. The `joinHub` rig is not on the card (F4).
- **Card 6** (start-script-keeps-release)
  - Test seams: held.
  - Doc text: held for `farmdoc.go:66`, `farmssh.go:517` (`farmStartCmd` Long), `cmd/lym/farm.go:98-102` (`runFarm`) and the `renderStartScript` header. **Broken** for `farmssh.go:413`.
  - Card order: **broken**. The card's own test rig cannot write the refused record (F5).
- **Card 7** (repin-from-start)
  - Test seams: held. `SocketMessage` is unchanged, and the new test is tier0 and names the process-global state it touches.
  - Doc text: held for `farmlisten/doc.go` and `farmdoc.go`, both on the card.
  - Card order: held.
- **Card 8** (release-docs-and-pattern)
  - Doc text: held. The 166-byte `PATTERN.md` line fits the 171-byte headroom. `PATTERN-cli-cobra` lines 47-48 and the `PATTERN-gate-farm` background stay true.

**Findings**

**F1 — BLOCKING, consistency, card 4**
- Location: `internal/farmserve#updater.swap`.
- Summary: card 4 breaks `TestACallerWhoseUpdateTheFarmCannotPutInPlaceIsClosedWhenTheRefusalLifts` (tier1), which no card lists.
  - The test begins an update directly through `u.begin`, so no release is attached and none is stored.
  - Under card 4, `updater.receive` gives up an update whose plugin tar has not arrived. The probe-retry path the test drives is never reached.
  - Even past that point, the new swap keeps its own binary as previous only while a release runs. The rename failure the test relies on ("The server's own binary is absent, so keeping it as the previous one fails") no longer happens. The swap would restart instead, and `updaterIn`'s restart fails the test.
  - So card 4's batch gate fails. The fix is to put the test on card 4 with a stored release and an incoming release attached, or to move its rename-failure check.
- Evidence: `internal/farmserve/update_integration_linux_test.go:193-264` (lines 200-201, 217, 248); `internal/farmserve/update.go:398-409`.

**F2 — MEDIUM, consistency, card 4**
- Location: `internal/farmserve#TestUpdate`.
- Summary: under card 4, the subtest `ACallerOfAnotherBuildUpdatesTheFarmOnceItsActiveRunEndsAndHoldsEveryNewGrantTillThen` fails at `checkInstalled`.
  - Card 2 gives its first listener a release of `own`, the farm's own build. That release is stored by the migration path.
  - The second hub's push then swaps while a release runs. Card 4 keeps the old binary as `lymfarm.previous` with its record, and card 3's `connected` keeps it.
  - `checkInstalled` waits for the previous binary to be removed, so it times out. Card 4 lists only the probe-refusal subtests, the previous-binary subtests and a new subtest.
- Evidence: `update_integration_linux_test.go:169-177` and `:335`; card 4 Intent, "keeps its own binary as lymfarm.previous … only when releaseStore.running names a release"; card 3, "`updater.connected` keeps the previous binary … when `keepsPrevious` holds".

**F3 — LOW, consistency, card 4**
- Location: `internal/farmserve#connection.requestLease`.
- Summary: the doc comment "A caller of another build than the farm's is refused at once" becomes false.
  - After card 4, `mismatch` is set only by refusals (an `UpdateRequest`, a key mismatch, a push refusal).
  - A releases-aware listener of another build is given runs by the farm and stays down only through its own `BuildDown`.
  - No card lists `requestLease`.
- Evidence: `internal/farmserve/connection.go:271-273`.

**F4 — MEDIUM, consistency, card 5**
- Location: `internal/farmserve#joinHub`.
- Summary: card 5's broad test cannot pass from the state card 2 leaves.
  - Card 2 rewrites `joinHub` so every joined listener holds a release, signed by the machine's own key.
  - Card 5's receivers joined through `joinHub` need a pin only, no own key and no release (steps 2 and 3). An own-key machine gets `DecisionNone` from `lymrelease.Decide` and never installs.
  - Card 5 lists `joinHub` only under Uses, never under Edit.
- Evidence: card 2 Intent, "`TestUpdate` … and its helpers `startUpdatingFarm` and `joinHub` give each listener a `releasekit` machine holding a release … as the machine's own key"; `internal/lymrelease/decide.go:55-57` (`trust.Own` → `DecisionNone`); `update_integration_linux_test.go:137-153`.

**F5 — MEDIUM, consistency, card 6**
- Location: `internal/gatecli#TestStartScript`.
- Summary: the failing installed release in card 6's rig is "a script that runs the built `lym` for the refuse mode".
  - `farmRefuseReleaseCommand` takes the install directory from the running executable, "as `farmServe` takes it". That is `os.Executable`, which resolves to the built `lym` outside the install directory.
  - So the record is written to the wrong directory. The subtests that rely on the installed binary writing the record fail at card 6's gate, including `AnInstalledReleaseThatFailsWithNoPreviousIsRecordedAndItsBuildNotFetched`.
  - The fix is to pass the install directory to the mode as an argument, or to have the script run a copy inside the install directory.
- Evidence: card 6 Intent and Test; `cmd/lym/farm.go:351-358` (`farmServe` uses `os.Executable`).

**F6 — LOW, consistency, card 6**
- Location: `internal/gatecli#startFarmOverSSH`.
- Summary: the doc comment "The script first installs this hub's farm server from the listener when the installed one is of another build" becomes false once the farm holds a release. No card lists `startFarmOverSSH`.
- Evidence: `internal/gatecli/farmssh.go:411-414`.

No throwaway repositories created.

Tool calls:
1. Grepped `//lym:seam` markers and reflective field tests for `farmlisten`, `farmserve` and `lymdirs` structs: the manifest held only farmwire's seam list.
2. Grepped `pattern/`, the package `doc.go` files and `docs` for update-path text: needed to find doc text that no card lists.
3. Grepped the `gatecli`, `farmlisten`, `farmserve` and `cmd/lym` sources for comments describing the swap: same purpose, at symbol level.
4. Read `farmssh.go` around line 413 and the `# Update` section of `farmserve/doc.go`: needed the owner of the line-413 comment and the doc's whole update text.
