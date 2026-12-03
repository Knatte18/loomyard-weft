# Lens review

Every lens fork returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Duplicates across lenses are merged and named together.

- coverage 1, BLOCKING — fixed as proposed: card 22 makes `creelcli#hubGeometry` take an area hub's shortname and socket from its registry entry outside an area too, so the relay's mailbox reads no Bolt record.
- coverage 2 + guard-reach 6, MEDIUM — fixed as proposed: card 22 routes host-side `creelengine#Client.connect` and `creelengine#socketAnswers` through `DialBeneath` under the creel root, and `slackengine#LoadConfig`'s hub layers through `OpenBeneath`.
- coverage 3, MEDIUM — fixed as proposed: card 13 adds a tier1 `TestAreaCLI` subtest that plants a link at the hub's runproc owner directory and shows `lym area stop` follows none of it.
- coverage 4, MEDIUM — fixed as proposed: card 13's `TestArea` gains the pane's unlink and bind attempts at the supervisor socket.
- coverage 5, MEDIUM — fixed as proposed: card 13's `TestArea` has the test send `boot` with `<hub>/x/wt` through `Dial` and assert the refusal.
- coverage 6, MEDIUM — fixed as proposed: card 16 adds the pure judge `areaengine#CheckLegacyTIOCSTI` with `TestCheckKernel` rows, and drops the host-dependent skip.
- coverage 7, MEDIUM — fixed as proposed: card 17's `TestAreaHubRefusal` adds `--hub-path` rows for `reed watchdog` and `creel daemon` and a told plan-directory row through `lymcwd`'s guard; the `slack relay --area-supervised` row is card 23's `TestAreaCLI` subtest.
- coverage 8 + guard-reach 11, LOW — fixed differently: no test was proposed, and the branch is unreachable, so card 14 makes the outside `BootArea` branch a fail-loud wiring guard naming `lym area start`, then `lym reed attach`, and drops `lym area start --hub`, which nothing else calls.
- coverage 9, LOW — disputed, every fix worse: a real `git push` needs either GitHub over the network (tier4, outside `TestArea`'s tier2) or a production knob to point the area's helper at another host, an unbounded escape hatch in the area environment card 6 builds keyed to `github.com`. `git credential fill` is the call git's push makes to the helper, so the subtest reaches the same path.
- coverage 10, LOW — fixed as proposed: cards 12 and 13 find the host tmux socket under `$TMUX_TMPDIR/tmux-<uid>`, `/tmp/tmux-<uid>` when unset, as tmux places it, so the test's server is found.
- coverage 11, LOW — fixed as proposed: card 3's `MarketplaceDirs` also answers every marketplace's `installLocation`, and `TestCheckWrites` gains the row.
- coverage 12 + guard-reach 4, MEDIUM — fixed as proposed: card 17's `underAreaHub` makes an exempt verb under an area hub skip the logger arm and stencil seed, and `notifyExitAndSweep` skip `NotifyExit`'s arm and the sweep.
- coverage 13, LOW — fixed as proposed: card 15 adds the tier0 `Proc.CapAdmission` judge and `TestCapAdmission` over recorded proc trees; the supervised-relay refusal gets card 23's tier1 subtest.
- row-validity 1, MEDIUM — fixed as proposed: card 22 exports `ForwardingOnIn` through `export_test.go` for the external `TestForwarding`.
- row-validity 2, MEDIUM — fixed as proposed: card 23 puts the inside branch in `slackengine#starter.ensure` with two starter seams, and the row builds its starter through the `StarterWithArea` export helper.
- row-validity 3 + row-validity 4 + guard-reach 10, MEDIUM — fixed differently: making `OutsideAreaHub` pure, as proposed, still leaves both refusals unreachable behind D7's `RootCheck`. Card 18 drops `OutsideAreaHub` and its rows, writes both spawn-site refusals as fail-loud wiring guards over `Proc.IsAreaHub`, and drops its `TestArea` subtest; `IsAreaHub`'s own rows move to card 2.
- row-validity 5, MEDIUM — fixed differently: rather than pinning every existing fixture, which would touch many hand-built `&Claude{}` and `&Codex{}` receivers, a nil or empty seam now reads as outside and the production constructors set the inside test (`claudeengine#New`, `codexengine#NewFromConfig`, `battencli#landDeps`, `productionStarter`, `installAreaSeams` for the token). The overview's Shared Decision records the rule.
- row-validity 6, LOW — fixed as proposed: card 17 adds an `isAreaHub` field to `machinecli#deps`, nil reading as no area hub, and an `area` field to `hubFixture`.
- row-validity 7, LOW — fixed as proposed: card 22's `TestSlackGeometry` row writes a registry entry through `RecordArea` and asserts its shortname wins over Bolt's.
- row-validity 8, LOW — fixed as proposed: card 12's `TestAreaCLI` keeps one `write` row (`~`), leaving the rest to `TestCheckWrites`.
- row-validity 9, LOW — fixed differently: card 9's capper writes a marker inside `CapMemory` and the command is `test -e <marker>`, so a release before the cap fails the run. That replaces the cmdline check, and the proposed after-exec cgroup report would not see the order either.
- way-forward 1 + guard-reach 3 + guard-reach 7 + guard-reach 8 + way-forward 14, BLOCKING — fixed as proposed: card 2 adds `Proc.IsAreaHub` (area file or a scope holding a process), and `FindAreaHub`, attach, `ReedGeometry`, `SlackGeometryOf` and the spawn guards use it, so `lym area stop` finds a hub whose file is gone. Attach refuses that hub, naming `lym area stop`.
- way-forward 2, BLOCKING — fixed as proposed: card 12's `start` checks every `read`, `exec`, `write` and `connect` entry exists, and creates the token, Slack and Go-cache directories. `init` writes the host files only when they exist, and card 3's ruleset gives no rule to a host path left empty.
- way-forward 3 + guard-reach 9, BLOCKING — fixed as proposed: card 16's `wait` checks the named pid's parent behind a pidfd, then blocks until the child's `enter` records it or the child exits.
- way-forward 4 + guard-reach 12, MEDIUM — fixed as proposed: card 12 makes `init`, `show`, `start` and `stop` refuse inside an area, naming a host shell.
- way-forward 5, MEDIUM — fixed as proposed: card 13's `stop` runs every step, then fails naming each failed step; with no user bus it names a desktop terminal whose session reaches the bus.
- way-forward 6 + way-forward 13, MEDIUM — fixed as proposed: card 7's `Dial` names `lym area start` with no record, and `lym area stop` then `lym area start` for a dead socket. `DialInside` failures carry the same restart way forward, which cards 14, 15 and 23 pass on.
- way-forward 7, LOW — fixed as proposed: card 2's `LoadFile` names correcting the file by hand, or removing it and running `lym area init`.
- way-forward 8, LOW — fixed as proposed: card 12's `init` refusal names editing the file, or `lym area stop` and removing it.
- way-forward 9, LOW — fixed as proposed: card 12's scope failure names a desktop terminal whose session reaches the user bus, and its wait timeout names `lym area stop`, then `lym area start`.
- way-forward 10, LOW — fixed as proposed: cards 1 and 12 name removing the directory or fixing its owner and mode, then `lym area start`.
- way-forward 11, LOW — fixed as proposed: card 7's unknown verb names a restart, and card 11's `boot` refusal, `exec` refusal and card 23's bad prime each name their next step.
- way-forward 12, LOW — fixed as proposed: card 16's attach ends the scope's processes it can name through `EndProcess` when `StopScope` fails, and exits naming `lym area stop` from a desktop terminal.
- guard-reach 1, BLOCKING — fixed as proposed: card 14's in-area `BootArea` asks `boot` with no worktree and creates the session through the running server under the held lock. Only attach sends a worktree (card 11), so no lock cycle remains.
- guard-reach 2, BLOCKING — fixed as proposed: card 8's `LockHolder` takes a device and inode, and cards 12 and 13 open `daemon.lock` with `OpenBeneath` and `fstat` it.
- guard-reach 5, MEDIUM — fixed as proposed: card 17 makes `hubregistry#Records.Live` and `Records.Record` skip the Bolt read of a hub whose area is not off, with a `TestAreaHubsInLiveLookupAndFind` row.
- forced-edits 1, BLOCKING — fixed as proposed: card 22 routes `bridgeSender.sendOne` and `bridgeReader.handleEnvelope` through `forwardingOnIn`.
- forced-edits 2, LOW — fixed differently: the glyphs stay. `loom-plan-checks-spec.md` says a member declared once per mutually exclusive build-constraint set resolves as one member, which covers the `_linux`/`_windows` pairs. Card 9 now states that only the Linux declarations change.
- forced-edits 3, LOW — fixed as proposed: cards 15 and 17 put `cmd/lym#TestPersistentPreRunE_InstallsSeams` under Edit to pin `installAreaSeams` and `lymcwd.InstallHubGuard`.
- forced-edits 4, LOW — fixed as proposed: card 22 extends `pattern/PATTERN-cli-cobra.md` with the `areacli` imports and the `slack-setup` mount.
- forced-edits 5, LOW — fixed as proposed: card 25 also edits the overview's slack and reed bullets.
