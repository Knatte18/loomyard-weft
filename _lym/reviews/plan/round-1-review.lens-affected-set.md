```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each change a card makes, I found what reads or asserts it outside the card and which card covers it.

**Per change: what reads it, and which card covers it**

- **Card 1: `planReconcile` and `ownWindowsHoldingNoStrand` take a new `recordBound` parameter.**
  - Set: `reconcile.go:220` (`reconcileLocked`), `reconcile.go:128` (`planReconcile` calls `ownWindowsHoldingNoStrand`), `reconcile_test.go:274` (`TestPlanReconcile`), and the in-body comment `reconcile.go:91-93` that says `exemptPaneIDs` and `anyBoundPresent` come from strand bindings alone.
  - Covered by card 1, which edits all four. Held.
- **Card 1: reconcile spares, and resume and the add path restore, record-bound panes.**
  - Set: `internal/reedengine/doc.go` (its untracked-pane reap bullet), the `reconcileLocked` doc comment, and the existing tier2 resume and add tests.
  - Card 1 covers `doc.go` and the D8 "unchanged" claim. Held.
- **Card 2: `Engine.recordPanes`, and the record-pane branches in `RemoveStrand`, `EndStrandProcess` and `launchStrandLocked`.**
  - Set: the `EndStrandProcess` doc (`hold.go:24-28`), the `launchStrandLocked` doc (`spawn.go:39-85`), `TestStrandIdentityRecords`, and `reedengine/doc.go`.
  - The default mode keeps today's behaviour, so no existing reader is falsified. Card 2 covers the test and `doc.go`. Held.
- **Card 3: `tenterSeams.required` field, new `RevivalWrapRequiringTenter` and `Runner.RelaunchUnderAccount`.**
  - Set: the `tenterSeams{` literals in `tenter.go`, `tenter_test.go`, `tentcredentials_test.go`, `fixture_test.go` and `tenterreach_test.go`. They are keyed literals, and the new field defaults to zero. Also the `launchWithTenter` doc comment ("logs a warning and returns launch unchanged") and `shuttleengine/doc.go`.
  - Card 3 edits `launchWithTenter` and `doc.go`. Held.
- **Card 4: `Options.Broker`, `Request.Broker` and `Response.Broker` fields, four new verbs, and a broker route in `serve`.**
  - Set: `server.go` `serve` and `dispatch`, `TestDaemon_Protocol`, the import scan `TestCreelStore_DeliverySeamImports`, `creelengine/doc.go`, and the `docs/overview.md` creelengine and creelcli lines (`overview.md:431-432`).
  - No reflective test enumerates the fields or verbs: no `knownVerbs`, `allVerbs` or `verbSet` exists in creelengine. Covered by cards 4 and 9. Held.
- **Card 5: new export `webstercli.RunDeps`.**
  - Set: `webstercli/doc.go`. Covered by card 5. Held.
- **Cards 6 and 7: new package `internal/strandbroker` and new role `runproc.RoleBrokerRunner`.**
  - Set: the `docs/overview.md` package tree, `runproc/doc.go:8-10` (the roles under `HubOwner`), and `end.go:118-120` (`subjectPassSpared`, deliberately not joined).
  - The role-constant readers are the `end_test.go` rows (`end_test.go:518-571`) and `serveopts_test.go:153`. They name specific roles, and none enumerates the whole set. Covered by cards 6 and 7. Held.
- **Card 8: new hidden verb `broker-run`, and an extra name in the `resolvePersistentPreRun` skip list.**
  - Set: the `cli.go:281` skip and its doc comment, which card 8 edits; `Command`; `loomcli/doc.go`; the `docs/overview.md` loomcli line; and the `cli_test.go:64` pusher-skip test, which is untouched.
  - No other list names loom's hidden verbs: `drive` is named only in docs and comments. Covered by card 8. Held.
- **Card 9: `daemonOptions` fills `Broker`.**
  - Set: `TestDaemonOptions_FallBackAfterTheModulesStaleBound`, `creelcli/doc.go` and `creelengine/doc.go`. Covered by card 9. Held.
- **Card 10: `primeTick` gains the creel restart.**
  - Set: `beamcli/doc.go`, which card 10 covers.
  - Also the `docs/overview.md:306` beamcli line, which lists the prime dobby's restarts ("the prime's carrying the hibernate request and bringing back the Slack relay"). No card covers it. **Partial.**

**Findings**

1. LOW, consistency, card 10 (`_lym/plan/10-dobby-creel-restart.md`). Card 10 adds a third duty to the prime dobby's tick, but the `docs/overview.md` beamcli line still lists only the hibernate request and the Slack relay. The card's Extends names only `internal/beamcli/doc.go`.
   - Evidence: `docs/overview.md:306`.
   - Fix: add `docs/overview.md` under card 10's Extends, and have the beamcli line name the creel daemon restart while `shuttle.tenting` is on.

Tool calls:
1. Grepped callers of `planReconcile` and `ownWindowsHoldingNoStrand`, the `tenterSeams{` literals, the readers of the runproc role constants, and the files naming hidden loom verbs. The manifest held the definitions but not these readers.
2. Grepped the loom pusher skip, the readers of the creel verb set, and any reflective verb-set test. The manifest lacked these.
3. Grepped for lists naming loom's hidden `drive` verb, its mentions in `docs/overview.md`, and the internal audience annotation. I needed to know whether some shared list must also gain `broker-run`.
4. Read the `docs/overview.md` lines for each changed package. The manifest did not include `overview.md`.

No throwaway repository was created.
