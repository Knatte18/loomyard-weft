# Lens review

Every lens fork returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Findings two lenses raise are judged once, under the first lens named.

- coverage 1 + way-forward 6, BLOCKING — fixed differently: the proposed fix keeps `loom-resume` on a live pane and records the departure; instead every relaunch kind targets a held or unbound strand as D3 states, and `loom-resume` replays the held driver through the new `ReplayHeldStrand` and then types the resume line into the replayed pane (cards 2, 6, 8, Shared Decisions), which makes the `TestDecide` row agree with the rule with no departure from D3.
- coverage 2, MEDIUM — fixed differently: the answer stays the target's shuttle run directory under `.lym`, because shuttle creates the run's own directory inside the runner after the answer (`internal/shuttleengine/rundir.go:245`, `createRunDir`); card 7 and Shared Decisions now state that reading and its reason.
- coverage 3, MEDIUM — disputed, premise false: the decision record's Goal names the kind's code as "`account` through shuttleengine's account move (accountrelaunch.go)", whose destination is the account the hub's mapping resolves (`relaunchUnderAccount`, `internal/shuttleengine/accountrelaunch.go:253`); the plan runs exactly that, and Shared Decisions now says so.
- coverage 4 + row-validity (card 2 `Bindings` claim), MEDIUM — fixed as proposed: card 2's subtest gains a row calling `ListServerPanes` and `Bindings` over a fake `list-panes -a` answer with a live and a dead pane.
- coverage 5, MEDIUM — fixed as proposed: `TestDecide` gains `Place` rows for a record on another socket, a pid mismatch and two records binding one pane.
- coverage 6, MEDIUM — fixed differently: `TestDaemon_Protocol` gains the other-area refusal row on a broker verb as proposed; the `Gone` poll gets no row, since `serveBroker` reuses `peerProcess.gone`, the check `resolve` already runs, for which `internal/creelengine/server_test.go` holds no exited-peer row either (grep for `exited before` finds none), and provoking it needs a peer that exits between connect and read.
- coverage 7, MEDIUM — fixed differently: no success row, since a kind run to success needs a live provider session, which only tier3 reaches (`PATTERN-test-speed`, Only `tier3` tests reach an LLM); card 8 gains the tier1 `TestBrokerRunCmd_RecordsAKindsRefusal`, which reaches a kind's dispatch (`loom-step` on a pair with no loom run) and the recording of its answer.
- coverage 8 + row-validity (card 8 tenter row), MEDIUM — fixed as proposed: `runBrokered` resolves the target before the tenter check, so the tier0 rows record their own cause.
- coverage 9 + guard-reach 4 + way-forward 1, MEDIUM — fixed as proposed: cards 3, 6 and 8 and Shared Decisions state that `tenting.Look()` finds no tenter only off Linux or with an unresolvable lym binary (`internal/tenting/tenting.go:299-317`), and the refusals name that cause, its fix with a daemon restart from a host shell, or turning `shuttle.tenting` off.
- coverage 10, LOW — fixed as proposed: `TestDecide` gains `TurnHookCommand`, `AllowRawTmux` and `AwaitedShellPrefixes` rows.
- coverage 11, LOW — fixed as proposed: card 6 defines `ProviderEngines` as the engines `shuttleengines` registers, each launching an LLM provider session.
- coverage 12, LOW — fixed as proposed: card 6 defines `Worktree.Path` as the pair's worktree root, `lymcwd.Location.WorktreePath()`, against which shuttle resolves output files.
- coverage 13, LOW — fixed differently: card 1's subtest gains a `liveRecordBindings` pid row and an other-anchor `restoreRecordBindings` row; the calls in `Resume` and the add path run only against a live tmux server, which the existing tier2 resume and add tests drive, so they get no tier0 row.
- coverage 14, LOW — disputed, every fix worse: driving `primeTick` needs a hibernate carrier, an autonomy module and pushers (`internal/beamcli/dobbyprime.go:108-116`), and its `ensureSlackRelay` starts a real relay through `creelcli.StartHubDaemon` (`internal/beamcli/dobbydeps.go:1100`), a spawn tier0 forbids (`PATTERN-test-speed`); the helper the tick calls holds the restart.
- coverage 15, LOW — fixed as proposed: `TestDecide` gains a gone-runner `list` row and a `loom-step` attempt-mismatch row.
- coverage 16, LOW — fixed as proposed: card 1 and Shared Decisions state why D8 holds: spare and restore act only where the records and reed.json disagree, which no untented session leaves.
- row-validity (card 8 pre-run), BLOCKING — fixed as proposed: card 8 edits `loomCLI.resolvePersistentPreRun` to skip `broker-run` (`internal/loomcli/cli.go:281`), and the `loom-step` kind arms itself through `c.arm` on the target anchor.
- row-validity (card 2 `RemoveStrand` row fake), MEDIUM — fixed as proposed: the row names `answerWindowPanes` listing `%2` and `%9` beside the `list-panes` answer.
- row-validity (card 2 `RelaunchStrand` row), MEDIUM — fixed as proposed: the row now asserts `recordPaneLocked`'s empty answer for a held, unbound strand whose reed.json names `%9`.
- row-validity (card 10 switch row), MEDIUM — fixed differently: rather than building a Bolt dir and writing config at tier0, `ensureCreelWhileTenting` takes a switch reader, which `primeTick` fills from shuttle's config; rows cover on, off with a nil error, and an unreadable switch.
- row-validity (card 1 anchor filter), LOW — fixed as proposed: `restoreRecordBindings` takes the anchor, with a row for another worktree's record.
- row-validity (card 6 `%2` row), LOW — fixed as proposed: the row is dropped and card 6 points at card 2's reed row for the criterion.
- row-validity (card 7 handler wiring), LOW — disputed, every fix worse: `Deps.Wire` returns concrete `*reedengine.Engine` and `*shuttleengine.Runner`, so a tier0 drive of `Serve` needs a stand-in of those modules, which `PATTERN-test-stand-ins` forbids; the rules it carries out are held by `TestDecide` and card 2's rows.
- guard-reach 1, BLOCKING — fixed as proposed: card 2's record-pane mode covers `EndStrandProcess`, which the account relaunch's stop calls (`internal/shuttleengine/stop.go:147`), so it kills only the record's pane.
- guard-reach 2, BLOCKING — fixed as proposed: card 2 adds `ReplayHeldStrand`, a one-strand relaunch through `launchRevivedLocked` under the revival rewrite, and card 8's `replay` uses it in place of `Resume`, which holds a held strand down (`internal/reedengine/lifecycle.go:825`).
- guard-reach 3, MEDIUM — fixed as proposed: card 1 restores record bindings in `AddStrandUnless`'s `IfAbsent` branch and in `reclaimDeadNameLocked` before their liveness checks.
- guard-reach 5, LOW — fixed as proposed: card 4 states the nil-broker refusal as a fail-loud wiring guard and drops its row and its restart way forward.
- guard-reach 6, LOW — fixed as proposed: card 2's row asserts `recordPaneLocked`'s answer directly, so it tells the mode from the default.
- way-forward 2, MEDIUM — fixed as proposed: `ReplayHeldStrand`'s not-held refusal and card 8's recorded relaunch refusals carry D3's way forward, `lym reed remove` from the host shell and starting the strand again.
- way-forward 3, MEDIUM — fixed as proposed: card 6's refusal of an `end` with no binding names removing the strand with `lym reed remove` from the host shell.
- way-forward 4, LOW — fixed as proposed: `Place`'s no-record refusal names starting the strand again.
- way-forward 5, LOW — fixed as proposed: `RelaunchUnderAccount`'s no-run-record refusal names a `replay`, or `lym reed remove` and a fresh start.
- forced-edits 1, LOW — fixed as proposed: cards 4, 6 and 8 extend `docs/overview.md` for the creel lines, the new package line and the loom hidden verb.
- forced-edits 2, LOW — fixed as proposed: card 1's doc change rewrites the untracked-pane reap bullet.
- forced-edits 3, LOW — fixed as proposed: card 7 lists `internal/runproc/doc.go` under `Edit`.
- forced-edits 4, LOW — fixed as proposed: card 7 states `RoleBrokerRunner` stays out of `subjectPassSpared` and why.
