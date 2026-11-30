```yaml
lens: forced-edits
outcome: reported
```

I reviewed the plan's 18 cards through the forced-edits lens. Two cards break the build of `internal/gatecli`'s tests, two moved files lose helpers no card gives them, and several documents and member lists go wrong without a card naming them.

1. **BLOCKING** (Card 5): deleting `internal/gatecli#tierMemoryCapLine` leaves a test that still calls it.
   - Evidence: `internal/gatecli/tierrun_memorycap_linux_test.go:290` has `capLine := tierMemoryCapLine("tier1", memoryMB)` inside `internal/gatecli#TestRunTierMemoryCapKillsARunawayCommandAndNamesTheCap`.
   - Card 5 deletes the member but does not list that test under `Edit`. Card 5's own Intent relies on the same test to keep covering the cap mapping.
   - Fix: list the test under `Edit` and point it at `gaterun.TierMemoryCapLine`.

2. **BLOCKING** (Card 6): renaming `untrackedWorktreeFiles` to `gaterun.UntrackedFiles` breaks a test that stays in `gatecli`.
   - Evidence: `internal/gatecli/strayfiles_integration_test.go:156` calls `untrackedWorktreeFiles(root)` in `internal/gatecli#TestRunTierCheckedHoldsEveryAttemptToTheFirstListing`.
   - Card 6 does not list that test.
   - Fix: add it under `Edit` and call `gaterun.UntrackedFiles`.

3. **MEDIUM** (Card 5): the moved `memoryguard.go` calls `printLine`, which stays in `gatecli`'s `tierrun.go`.
   - Evidence: `internal/gatecli/memoryguard.go:287` calls `printLine(g.out, line)`; it is defined at `internal/gatecli/tierrun.go:972`.
   - No card gives `gaterun` its own copy, so the moved file does not compile as Card 5 states it.
   - Fix: add a `Create` handle such as `internal/gaterun#printLine`, or state the inline write in the Intent.
   - The same is true of the `keyName` and `tierKeyName` calls in `memoryguard.go`, `watchdog.go` and the cap-line helpers. Card 5 names the `ConfigModule` constants but no key-name helper in `gaterun`.

4. **MEDIUM** (Card 5): the `roleClause` change is mislabelled and points at no declaration.
   - Evidence: `roleClause` is declared twice already, at `internal/gatecli/tiers.go:30` and `internal/gateslot/config.go:25`.
   - Card 5 lists `internal/gatecli#roleClause` under `Uses`, but its Intent says to export it from "the package that declares it once for both". That changes the constant, so it belongs under `Edit`.
   - The card names neither the exported handle nor `internal/gateslot#roleClause`.
   - Fix: add a `Create` handle such as `plan:internal/gateslot#RoleClause`, and put both existing declarations under `Edit`, so the moved cap lines have one constant to use.

5. **LOW** (Card 5): `execution.runBuild` also calls `carriedCapKillLine("the build", "")` at `internal/gatecli/build.go:63`.
   - The new `CarriedCapKillLine` takes a third argument, `sessionCapKey`.
   - Card 5's Intent says only that `runBuild` "uses ScopeStartRefusal". It should also say that `runBuild` passes the reed session-cap key name.

6. **LOW** (Card 6): two helpers the Intent keeps in `gatecli` are not listed as targets.
   - The Intent cuts `buildRoot` and `isDirectoryTarget` out of the moved `prebuild.go` into `gatecli`, but neither appears under `Edit`.
   - Evidence: `internal/gatecli/run.go:81` and `internal/gatecli/run.go:96` call `buildRoot`.
   - Fix: list `internal/gatecli#buildRoot` and `internal/gatecli#isDirectoryTarget`.

7. **LOW** (Card 2): sparing the listener makes three existing texts out of date, and only one is a target.
   - Evidence: `internal/runproc/doc.go:52-53` and the `EndSubject` doc comment at `internal/runproc/end.go:88` both list exactly "the board syncs, the detached pushes and the Slack relay".
   - `internal/runproc/doc.go:9` lists the hub roles as `RoleSync`, `RoleSlackRelay` and `RoleBoardServer`.
   - Card 2 puts `doc.go` under `Extends`, but rewriting those sentences changes what is already there, so it belongs under `Edit`.
   - The `end.go` comment belongs to `internal/runproc#EndSubject`, which no card lists.

8. **LOW** (Card 12): the `lymbin` package comment goes stale.
   - Evidence: `internal/testkit/lymbin/lymbin.go:1` says "Package lymbin builds the `lym` binary from `./cmd/lym` …".
   - Card 12 adds `BuildFarm` to the package but does not plan a change to that comment.

9. **LOW** (Card 14): the deploy's package comment is promised but no target covers it.
   - Evidence: `tools/deploy/main.go:1-19` says "it builds lym into the Go bin dir" and "-dev … writes lym into <repoRoot>/.dev-bin".
   - Card 14's Intent says the comment is updated, but only `tools/deploy#run` is listed.
   - The new tier1 test runs `go build`, while `tools/deploy/main_test.go:4` says "The tests spawn no git, go build or go env". The test must go in a new tier1 file, which the Intent should say, or that header becomes false.

10. **LOW** (Card 9, outside this lens): Card 9 has `farmwire` log a failed proof and a frame of an unknown run id, but D1 makes `farmwire` standard library only, so it cannot import `internal/logger`. The Intent should hand those logs to the caller or say which logger is used.

Tool calls:
1. Grepped `internal/gatecli/*.go` for every moved identifier outside the moved files: the pre-read named the callers of moved functions but not test or build references to the lines, refusals and stop types that are deleted or renamed.
2. Ran `lym quarry resolve` over the cards' existing glyphs and found where `roleClause` is declared, what `lymbin` holds and the `selfexec` test packages: the context held these names only as subagent prose, not quarry answers.
3. Read the allowlist in `internal/configreg/keynames_enforcement_test.go`, the `lym gate status` envelope tests, and `subjectPassSpared` in `internal/runproc/end.go`: the context lacked their text.
4. Grepped the spared-role lists in the `runproc` docs, the docs naming `tools/deploy`, the `lymbin` package comment and the `printLine` calls in the moved files: the context lacked their exact lines.
