# Lens review

Every lens fork returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Duplicate findings across lenses are merged into one line, naming each lens that raised it.

- way-forward 1 + guard-reach 1 (BLOCKING), card 16 re-pair moves the port: fixed as proposed — `pickListenAddress` takes `held`, read from `farmlisten.ReadState`, and keeps an address the hub's own live listener holds without binding; `TestPickListenAddress` and `TestFarmPair` gained rows for it.
- way-forward 2 (BLOCKING), card 3 refusal names pair, which meets the same refusal: fixed as proposed — the refusal names `lym config gate --layer machine --unset farm.listen`, then pair.
- way-forward 4 + guard-reach 2 + row-validity 2 (BLOCKING/MEDIUM), card 15 bind-cause row stops at the lock: fixed as proposed — the row stops the listener, holds the port with the test's own `net.Listen`, then starts `listen`; card 13's tier0 row holds the port the same way.
- forced-edits 1 (BLOCKING), card 5 deletes `tierMemoryCapLine` a test still calls: fixed as proposed — `TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap` is under Edit and uses `gaterun.TierMemoryCapLine`.
- forced-edits 2 (BLOCKING), card 6 renames `untrackedWorktreeFiles` a test still calls: fixed as proposed — `TestRunTierCheckedHoldsEveryAttemptToTheFirstListing` is under Edit and calls `gaterun.UntrackedFiles`.
- way-forward 3 (MEDIUM), a re-pair cannot reach a running farm: fixed differently — the proposal to have pair act on the running server needs the handoff, which the record gives farm-pair-bootstrap ("a start finding it held exits naming the running server until farm-pair-bootstrap adds the handoff"); instead the server writes its pid file after the lock (card 1's `FarmServerPidName`), `ErrRunning` names the pid and `wsl -d Ubuntu -u root -- kill <pid>`, and pair's output says a running farm keeps its pairing until stopped.
- guard-reach 3 + row-validity 3 (MEDIUM), card 11 pid the lock does not record: fixed differently — the proposal to drop the pid would leave way-forward 3 with no step; the server writes `lymdirs.FarmServerPidName` after taking the lock, and the row seeds it with 4242.
- coverage 2 + row-validity 1 (MEDIUM), card 5 deleted tests leave the tier-result mapping untested: fixed as proposed — `TestRunTierProcessCap` and `TestRunTierMemoryGuard` stay in `gatecli`, scripting `Guards`' exported run seams `ProcessCap` and `MemoryGuard` through `testRequest`, and `TestRunCommand`, which would repeat them, is dropped.
- forced-edits 3 (MEDIUM), moved files call `gatecli`'s `printLine`, `keyName`, `tierKeyName`: fixed as proposed — card 5 creates `gaterun`'s own `printLine`, `keyName` and `tierKeyName`.
- forced-edits 4 (MEDIUM), `roleClause` mislabelled and undeclared: fixed as proposed — card 5 creates `gateslot.RoleClause` and edits both `roleClause` declarations to it; `gateslot/doc.go` is under Uses.
- forced-edits 5 (LOW), `runBuild`'s `carriedCapKillLine` call: fixed as proposed — card 5's Intent says `runBuild` passes the reed session-cap key.
- forced-edits 6 (LOW), `buildRoot` and `isDirectoryTarget` unlisted: fixed as proposed — both are under card 6's Edit.
- forced-edits 7 (LOW), runproc's spared-role texts: fixed as proposed — card 2 edits `doc.go` and `EndSubject`.
- forced-edits 8 (LOW), lymbin package comment: fixed as proposed — card 12 edits `internal/testkit/lymbin/lymbin.go`.
- forced-edits 9 (LOW), deploy package comment uncovered and main_test.go header: fixed differently — `tools/deploy/main.go` under Edit replaces `tools/deploy#run`, since `redundant-file-target` refuses the file beside a member of it; the tier1 test goes in a new file and the order and stop test is tier0 in `main_test.go`.
- forced-edits 10 (LOW), farmwire logs while standard library only: fixed as proposed — `farmwire` logs nothing; callers log the failed proof, and an unregistered run id's frame goes to `control`.
- row-validity 4 (MEDIUM), card 7 tier0 test spawns git: fixed as proposed — the test drives a run with no invocation over `t.TempDir`, and `newStrayRepo` and `strayRequest` are dropped from Uses.
- row-validity 5 (MEDIUM), card 15 reflected and flipped-MAC rows need wire access: fixed as proposed — card 15 creates `reflectingClient`, over the handshake's raw layout card 9 now states, and `flipConn`.
- row-validity 6 (LOW), card 3 machine rows in the wrong table: fixed as proposed — they go in the machine sub-table with a new `wantListen` field.
- row-validity 7 (LOW), "both logs" unspecified: fixed as proposed — the test captures each process's stderr, and the listener and server print the failed-proof line there.
- row-validity 8 (LOW), card 10 refusal row repeats `ResolveLymBinary`'s tests: fixed as proposed — the row is dropped.
- row-validity 9 (LOW), card 11 backoff row never stops: fixed as proposed — the injected `After` cancels after the seventh wait, pinning 1, 2, 4, 8, 16, 30, 30.
- guard-reach 4 + coverage 7 (MEDIUM), `Receive`'s cap unreached: fixed as proposed — a `TestConn` row writes a raw oversized header.
- guard-reach 5 (MEDIUM), wrong-token rows expect an impossible split: fixed as proposed — both ends return `ErrProof` with no frame read.
- guard-reach 6 (LOW), `net.Pipe` deadlock: fixed as proposed — card 9 states each handshake write runs concurrently with the peer's read.
- guard-reach 7 + coverage 6 (MEDIUM/LOW), card 13 replace and drop rows: fixed as proposed — `TestRun` gained both rows.
- coverage 1 (MEDIUM), D6's write untested at tier0: fixed as proposed — `writeListenAddress` and tier0 `TestWriteListenAddress` over temp config dirs.
- coverage 3 (MEDIUM), start script and install program never run: fixed as proposed — card 16 splits out `renderInstallProgram` and adds tier1 `TestStartScriptInstallsAndStartsTheServer`, run without `wsl` against a test directory; the server's install directory becomes its own executable's (new Shared Decision), so no flag points it elsewhere.
- coverage 4 (MEDIUM), servers not started in a user and mount namespace: fixed as proposed — card 12 creates `internal/testkit/farmkit`, whose `Start` uses `CLONE_NEWUSER` and `CLONE_NEWNS`, and every tier1 server start goes through it.
- coverage 5 (MEDIUM), update frames and frame header not pinned: fixed as proposed — card 8 pins every frozen message's field names and card 9 pins the header bytes.
- coverage 8 (MEDIUM), two hubs' pairings: fixed as proposed — card 11 `TestRun` row.
- coverage 9 + way-forward 5 (MEDIUM/LOW), `listen` refusals untested and pointing at pair: fixed as proposed — each refusal names its own step (a hub directory, the config set, or pair) and has a tier1 row.
- coverage 10 (MEDIUM), `startFarmListener` branches: fixed as proposed — `TestFarmPair` rows for the kept listener pid and the ended old listener.
- coverage 11 (MEDIUM), no loopback candidate seam: fixed as proposed — `listen` takes a hidden repeatable `--candidate`, bounded in card 15's Intent.
- coverage 12 (LOW), backoff reset and failed proof as a failed pass: fixed as proposed — card 11 `TestRun` row.
- coverage 13 (LOW), lymfarm exits: fixed as proposed — card 13's tier1 test pins exits 3 and 2.
- coverage 14 (LOW), non-numeric port and port 0: fixed as proposed — card 3 rows.
- coverage 15 (LOW), unregistered run id: fixed as proposed — `TestMux` row.
- coverage 16 (LOW), silent dialler: fixed as proposed — handshake reads are bounded by `Timing.Silence`, with a row.
- coverage 17 (LOW), deploy order and stop: fixed as proposed — `installPrograms` with tier0 `TestInstallPrograms_WritesTheFarmFirstAndStopsOnAFailedBuild`.
- coverage 18 (LOW), `runListed` empty scope: fixed as proposed — card 7 row.
- way-forward 6 (LOW), `ErrRunning`'s message closes with the window: fixed differently — the proposal to drop `exec` breaks D2's start script, which "execs the installed server"; `lymfarm` instead waits for a key on `/dev/tty` before exiting 3.
