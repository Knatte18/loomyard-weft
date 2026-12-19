# Card 34 — beam-cut

**Edit:**
- `internal/beamcli#`

**After:**
- `1-cmd-wiring-table`
- `7-drift-cut`
- `16-farm-cut`
- `21-orch-cut`
- `26-orchcli-cut`
- `27-beam-rig`
- `28-beam-dobby-rules`
- `29-beam-land-rules`
- `30-beam-cli-flow`
- `31-beam-tick-flow`
- `32-beam-deps-flow`
- `33-beam-teardown-flow`

**Intent:**
Cut `internal/beamcli`'s narrow tests from the redundancy report, one card for the package, then take D7's after figures of the six packages.

1. Work from the before-cut report card 27 took at `.scratch/test-redundancy-test-cut-cli-misc.md`, before any test of the package was deleted; its stderr line and the package's candidate list are the evidence, and the file is not committed.
   When card 27's command failed or was refused, the card deletes by D5's criteria alone.
2. Delete a listed candidate when D5's Deleted criteria hold: `TestDobbyRules`, `TestLandRules`, the four flows of cards 30 to 33 or a kept table asserts the same outcome over a case that reaches the same branch;
   or it re-checks a lower package's answer, such as `internal/beamsetting`'s settings, `internal/orchcli`'s hold, `boardengine`'s owner reading or the lock and gate-slot semantics;
   or it pins static wording; or it exists for one past finding with no kept break.
   Otherwise its case becomes a row of the kept test of its rule; `TestHubIntakeDeps_ReadsTheBoard`, `TestHubStopWorktrees_SplitsBeamsFromTaskPairs`, `TestDobbyStatus_ShowsTheIdentityRefusal` and `TestHubDobbyDeps_ABeamWithNoOwnerOfItsOwnIsUnderARootAdopt` keep one wiring row each where no flow holds it.
3. Keep `TestOverviewAutonomyTable_MatchesTheRenderer`, which `pattern/PATTERN-autonomy-table.md` cites, under its name (D5), and the `tier0` fake worlds per verb (D3).
4. Fold the three `writeBoard` closures and the repeated config-home `t.Setenv` pairs into one helper each in the rig, and delete every helper, fixture and export-for-test nothing reads after the cut (D5); no `tier1` test file outside the rig then declares a helper it holds (D3).
5. The change description's `internal/beamcli` list names, per deleted test, those cards 30 to 33 deleted included, the row or flow holding its rule, or names it as a wording pin, a lower package's answer, or a past finding with no kept break.
6. A comment naming a test, file or helper the cut removes or merges is updated (D8); the `cmd/lym` reasons naming `internal/beamcli`'s hubforge tests stay true.
   `cmd/lym#testOnlyCodeAllowed` names `internal/beamcli`'s tests as callers of `boardengine.WriteHold` and `slackengine.WriteSetup`: the cut keeps at least one test calling each, such as the tick flow's Slack post step, so those reasons stay true.
7. After this card's commit, the run's last change to the six packages, run `lym gate test --wait --tier 1 --no-carry --host local ./cmd/lym ./internal/driftengine ./internal/orchengine ./internal/orchcli ./internal/beamcli ./lymnet/farmserve` (D7).
   It counts only when it passes; a failing call is fixed in the package and test it names and run again.
   Read each package's `tier: 1` `latest` git calls and processes from `lym gate report --slug test-cut-cli-misc`'s `package_costs`, each `latest.measured` at or after the call's start, and the test lines and top-level tests other than `TestMain` by `wc -l` and `grep '^func Test'` over each package's `*_test.go`, for the change description beside the overview's before figures.
   `lymnet/farmserve` has no `tier: 1` row, since the network module's test main measures no cost, and the description says so instead of a figure.
   `internal/orchengine` holds no `tier1` test, so the description states it as having no `tier1` cost, as D7 asks, noting that its row reads zero git calls and processes.
   Any later change to the six packages, a review fixer's included, makes these figures stale: the call is repeated after the run's last such change, and only that call's figures count.

The package ends with fewer test lines and fewer top-level tests than its before figures in the overview, counting the tests cards 28 to 33 add.

**ImpactSummary:** Test-only across `internal/beamcli`'s `_test.go` files of both package sides, plus the closing measurement; production code and the cited test are untouched.
