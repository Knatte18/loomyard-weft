```yaml
lens: repo-invariants
outcome: reported
```

Repo-invariants lens: I checked each card for new test files' tier, doc text it makes false, seams it adds, and whether it can pass its gate in card order.

**Per-card list**
- Card 1: held. `main_test.go` stays a tier0 file, the folded tests are all tier0, and no doc or pattern file names a removed test or file.
- Card 2: held. The rig files hold no test function, so the tier-purity guard does not scan them. `!windows` is not a tier tag.
- Card 3: held. `steprules_test.go` is tier0 and pure, the doc text stays true, and no seam is added.
- Cards 4–7: held. No new file, no tier mix within a file, no doc text falsified.
- Card 8: held. No lymnet package outside farmserve imports farmserve, so switching three files to package `farmserve` makes no import cycle. No top-level name of package `farmserve` clashes with a moved helper.
- Cards 9–11: held. `connection.go` keeps its name on the daemon-wakeups list, and no doc text is falsified.
- Card 12: held. `exitcodes_test.go` is a tier0 file using `tiercheck.Require`, and `handoff.go` is not changed.
- Card 13: broken. The card runs after card 8, but its refs still name `lymnet/farmserve_test#…` (F1).
- Card 14: broken. Its targets and helper folds cannot compile inside package `farmserve` (F2, F3). Tier holds: the rows go from tier1 into tier1.
- Card 15: held. The sshd and probe test files are not switched by card 8, so its `farmserve_test#` refs still resolve.
- Card 16: broken. Its target misses the external test package (F4).
- Cards 17–21: held. All tier0 in `watcher_test.go`, `watchEnv` is a test struct, and no reflective seam test covers it.
- Card 22: held. Both new files are support files with no test function.
- Card 23: held. `choices_test.go` is tier0. `internal/orchcli/doc.go:197` still names `InstallPushNotifier` truly. `notifierwiring_test.go` reads only the call-site strings in the wiring, which do not change.
- Cards 24–27: held. Tiers match within each file.
- Card 28: held. The ratchet edit is listed and no deps field is added.
- Card 29: held. No deps field is added.
- Cards 30–33: held. Each new or receiving file is tier1, and each emptied file is deleted after card 27 moved its helpers.
- Card 34: broken. Its target misses the external test package (F4).

No `doc.go`, `PATTERN.md` or `pattern/` text names a production function the cards change. The `cmd/lym/cwdmutation_test.go` guard is keyed on no file of the six packages.

**Findings**

- **F1 — BLOCKING, consistency, card 13 (`_lym/plan/13-farm-serve-flow.md`).** Card 13 edits `lymnet/farmserve_test#TestRun` and uses `lymnet/farmserve_test#pipeDial`, `#awaitHello`, `#caller`, `#options` and `#waitRecorder`. Card 8, listed under its After, switches `serve_test.go` to package `farmserve` and moves those helpers into `rig_test.go`. At card 13's dispatch none of these glyphs exists; they are then `lymnet/farmserve#…`. Evidence: `lymnet/farmserve/serve_test.go:4` (`package farmserve_test`) and card 8's Intent (the switch of the package clause).

- **F2 — BLOCKING, consistency, card 14 (`_lym/plan/14-farm-run-session-flow.md`).** Card 14 says the deleted file's generic `outcomeOf` "folds into the rig's `outcomeOf`". The rig's version is not generic: `func outcomeOf(t, <-chan leaseEnded)` at `runsession_integration_linux_test.go:622`, which card 8 moves with "no body" change. The socket subtests call `outcomeOf[T any]` (`listenersocket_integration_linux_test.go:36`) on the `askLease` outcome and on `ranLease` channels. `awaitFile` returns a string (`:149`) and `waitUntil` returns nothing (`runsession…:240`). Card 14 does not target `lymnet/farmserve#outcomeOf` or `#waitUntil`, so once the rows sit in package `farmserve` they do not compile.

- **F3 — MEDIUM, consistency, card 14.** The Delete group removes every helper of `listenersocket_integration_linux_test.go`, including those the kept rows still call: `startFarm`, `startedFarm`, `lose`, `grantedLease`, `runLease`, `ranLease`, `runResultsLease`, `resultsOutput`, `holds`, `askLease`, `requireRefusal`, `waitForRelease` and `emptyTree`. Yet the Intent moves the needed ones into `rig_linux_test.go`, and neither that file nor any `Create` handle on package `farmserve` is a target. Executed as targeted, the `TestRunSession` rows lose their helpers. Evidence: `listenersocket_integration_linux_test.go:30-167`.

- **F4 — MEDIUM, design, cards 16 and 34.**
  - Card 16 targets `lymnet/farmserve#`, which is only package `farmserve`. Its steps also cut files of `lymnet/farmserve_test`: `probe_integration_linux_test.go` (`TestProbeSelfCheckThatFailsExitsFive`), `listenerdial_linux_test.go`, `probe_test.go`, `modes_test.go`, `launch_test.go`, `units_test.go` and `peerservice_test.go`.
  - Card 34 targets `internal/beamcli#` but `beamcli_test` holds `dobbyreexec_integration_test.go`, `dobbyreexec_unix_integration_test.go` and `status_integration_test.go`.
  - Both ImpactSummaries say "both package sides". `loom-plan-checks-spec.md:288` treats `<dir>` and `<dir>_test` as separate units. Evidence: the `grep -L '^package farmserve_test'` listing, and the `beamcli_test` file list.

**Tool calls**
1. Head build tags of sample test files and the `cmd/lym` tier guard list: to learn how tiers are declared, which the manifest lacked.
2. `cmd/lym/tierpurity_test.go` and `tiertags_test.go`: to see whether support files and untagged files are scanned.
3. Grep of the packages' `doc.go` files, `pattern/`, `PATTERN.md`, `contracts/` and the `cmd/lym` guards for the changed symbols and files: the doc-text check.
4. `cwdmutation_test.go`, `seam_enforcement_test.go`, the `doc.go` file maps and `beamcli/export_test.go`: to confirm the hits from call 3 and the seam scope.
5. Grep of `loom-plan-spec.md` and `loom-plan-checks-spec.md` for test-package glyphs: to see whether `<dir>_test` is a separate unit.
6. `loom-plan-checks-spec.md:260-295`: the unit-counterpart rule behind F4.

I created no throwaway repository.
