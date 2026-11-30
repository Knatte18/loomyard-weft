```yaml
lens: repo-invariants
outcome: reported
```

**Per card — invariants checked**

- **Card 1**: seams held (five frame types and every new message struct gain `FrameTypeValues`/`FieldNames` rows and `//lym:seam internal/farmwire#<Type>` lines); doc held (`farmwire/doc.go` extended; its Mux and "Hello carries ProtocolVersion alone" lines stay true); order held (every protocol-version test reads the constant: `farmserve/serve_test.go:286`, `farmlisten/run_test.go:37,188`).
- **Card 2**: tier tag held (tier1 file); pins held (`gitrepoPinnedRunBoundMethods`, `checkedCallPinnedRawSites` listed); order held.
- **Card 3**: order held (`identityOf` callers `buildvcs.go:52,62`, `buildvcs_test.go:35` all listed); seams n/a.
- **Card 4**: order held (`PrebuildLym` callers are only `tierrun.go:588` `runInvocations` and `copies.go:68` `runTierCopies`, both listed; `cmd/testtiming` test does not call it); tier tag held (tier1); doc held (`gaterun/doc.go` extended).
- **Card 5**: tier tag held (tier1, `_linux`); doc held (lymdirs and farmserve doc.go extended); order held (empty `RAMRoot` keeps existing `TestRun` rows).
- **Card 6**: tier tag held (tier1) but no `_linux` suffix (F4); PATTERN-test-isolation broken (F1).
- **Card 7**: tier tags held; `testOnlyCodeAllowed` and `unboundedWaitFiles` listed; PATTERN-test-isolation broken (F1); "spawns nothing" claims left stale (F3).
- **Card 8**: `farmlisten/doc.go` hold rule edited (held); `TestRun` subtest pinning replacement rewritten (held); `gatecli/doc.go:372` broken (F2).
- **Card 9**: docs held (farmlisten and gateslot doc.go extended, PATTERN-daemon-wakeups edited); order held (uses state fields card 8 adds, which comes first).
- **Card 10**: order held (`runReport` callers `report.go:84`, `report_test.go:77` listed); seams held (no reflective seam test over `RunRecord`/`Wait`); `gatecli/doc.go:752` broken (F2).
- **Card 11**: order held (uses `FarmLease` from card 9, record fields from card 10, both earlier).
- **Card 12**: order held; `gatecli/doc.go:326-329` broken (F2), and its Extends cannot rewrite it.
- **Card 13**: order held (state fields from 8/9, `Wait.Host` from 10, all earlier); doc `gatecli/doc.go:346-347,385-387` stays true but incomplete — covered by F2.

**Findings**

**F1 — BLOCKING, consistency.** Location: card 6 `internal/farmserve/runner_integration_test.go` and card 7 `internal/farmserve/runsession_integration_linux_test.go`. Both tests start a built `lymfarm` outside `lymbin.StartFarm` — card 6 execs `lymfarm run` directly; card 7 has the production `runSession` spawn the `BuildFarm`-built binary. `PATTERN-test-isolation` says "A test starts a farm server process, a built `lymfarm` or its start script, only through `lymbin.StartFarm`", and no card lists `pattern/PATTERN-test-isolation.md` or the lymbin package doc to admit the runner mode. Evidence: `pattern/PATTERN-test-isolation.md:196`; `internal/testkit/lymbin/lymbin.go:5-6,10`. Fix: start the runner through `StartFarm`, or add a card edit of `pattern/PATTERN-test-isolation.md` (and the lymbin doc) admitting a direct runner-mode start.

**F2 — MEDIUM, consistency.** Location: `internal/gatecli/doc.go`. Cards 8, 10 and 12 falsify lines of it and no card edits it (card 12 only Extends, which adds and cannot rewrite): line 372 "It holds one connection per farm that proves it holds the hub's token" (card 8 → one farm at a time); line 752 "prints one row per slug and gate key" (card 10 groups by host too); lines 326-329 "the slots, … and the rerun stay above that seam, so every form of attempt gets the same retry, report and green handling" (card 12's farm path takes its own lease, and its rerun runs outside `runWithSlots`/`retryTier`). Fix: move `internal/gatecli/doc.go` from card 12's Extends to Edit, or add it to the Edit list of cards 8, 10, 12 so each rewrites the lines it falsifies.

**F3 — LOW, consistency.** Location: card 7 / `internal/farmserve/dial.go:33` (`dialLoop` doc) and `pattern/PATTERN-daemon-wakeups.md:126-129`. Both say the farm server's dial loop "spawns nothing"; after card 7 the served connection starts `runSession`, which spawns `lymfarm run`. Card 7 lists the PATTERN file but its Intent only adds a bullet for the free-space sampler, leaving the dial-loop bullet as is, and `dialLoop` is not among card 7's Edit targets. Fix: card 7 rewrites both "spawns nothing" lines.

**F4 — LOW, consistency.** Location: card 6 `internal/farmserve/runner_integration_test.go`. The test relies on Linux-only behaviour (file descriptor 3 via `ExtraFiles`, unsupported on Windows by `os/exec`, and process-group ends) yet, unlike its siblings `ramroot_integration_linux_test.go` (card 5) and `runsession_integration_linux_test.go` (card 7), carries no `_linux` suffix. Evidence: card 6 lines 313, 328-334 vs card 5/7 file names. Fix: name it `runner_integration_linux_test.go`.

**Tool calls**
1. Grep of callers of `PrebuildLym`, `runReport`, `identityOf`, `ProtocolVersion`, and `//lym:seam` lines on changed types — card-order/seam check needed callers the manifest lacked.
2. Read of `copies.go` funcs, `cmd/testtiming/prebuild_integration_test.go` head, `gatecli/doc.go` report/status/farm lines and `gateslot/doc.go` — to confirm `PrebuildLym` callers and doc text the cards change.
3. Grep of lymbin farm function definitions, any `StartFarm` enforcement guard, stale doc phrases, and `PATTERN-gate-slot.md` — to check the test-isolation rule and doc falsification.
4. Grep of `PATTERN-leaf-packages.md` import sets, `gatecli/doc.go:322-332`, `gaterun/doc.go` — to check the executor-seam doc card 12 affects and the leaf import rule.
