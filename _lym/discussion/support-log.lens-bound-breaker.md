```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens on the decision record and support log. Each claim, bound and guarantee was attacked with a concrete case.

**Findings**

1. **MEDIUM, D8 and Acceptance D8: the tier1 "before" figure has no source.**
   - The record asks for tier1 git calls "measured on the merge base". `lym gate report`'s `package_costs` holds no tier1 baseline for any of these packages.
   - The rows shown during exploration carry `baseline` only at tier 2. Tier 1 has only `latest`, a run on Neve at 10:23 or 14:49, which is not the merge base.
   - A run cannot check out its merge base to re-measure; mutating git is not its to do.
   - Counterexample: the implementer reports a tier1 "before" from whichever run is `latest` in the report. That is a record from another branch's run, and it can include a merge of `git-reads-in-process` or not.
   - The record does not name the source of the before figure (the tier1 `latest` at a named date, or the tier2 baseline) and gives no proof that it reaches the merge base. This is the rubric's "prescribed measurement with no proof it reaches the changed path" and a deferred fact.

2. **MEDIUM, D5 (`internal/creelcli`): one hub for every `TestCreelCLI` step breaks the subtests' isolation.**
   - Today each subtest calls `newRig(t)`, which runs `hubforge.CopyHub`, so each subtest gets its own hub, daemon state and journal.
   - Counterexample: a later step asserts a log, stall or chase line by reading the journal (`awaitLogged`, `journalText`). It now sees the entries an earlier step wrote.
   - Two steps that both expect "no daemon" or "an empty mailbox" cannot both hold on one hub.
   - The record states no rule for the daemon and journal under a shared hub: a fresh daemon and socket directory per step, or steps that never assert absence. Only the git cost is addressed.

3. **MEDIUM, D2: a moved rule can only "read the same facts in the same order" when the reads are lazy.**
   - `Store.checkLocalSend` and the other tenting refusals in `internal/creelengine/tenting.go` read under the store lock and stop at the first refusal.
   - A pure function "over the facts the package read" needs every fact gathered first. Counterexample: a send that today refuses before reading the hub directory would now read it, a new read and a new failure path.
   - PATTERN-loom-core solves this with "the facts say which read is due next". The record neither adopts that nor bounds which rules may become eager. Either D2's guarantee is false, or D3's tenting and delivery moves cannot be done as stated.

4. **LOW, D1: "unexported function ... with a tier0 table test in that package" collides with external test packages.**
   - 17 of `internal/slackengine`'s 18 test files and 45 of `internal/boardengine`'s 63 are external (`_test` package).
   - A table test there of an unexported rule needs an `export_test.go` shim, which D6 at the same time says to delete when unused.
   - The record should say the table test lives in an internal-package test file, or goes through `export_test.go`.

5. **LOW, D3 (`internal/creelcli` "only a fold"): this contradicts the explore report.**
   - The explore named rules still mixed with I/O: `claimFor`, the mode and role choice in `postCmd`, the host-or-in-process choice in `hostmerge.go`, `hostrecords.go` and `brokerdial.go`, and the lost-start-race exit in `spawn.go`.
   - "Already pure, or table-tested" holds for `hubdirectory.go` alone.

6. **LOW, D7: the cap does not cover `boardtest`.**
   - `scankit.RequireFixtureBuilderCap` walks with `Shallow: true`, so `internal/boardengine`'s cap ignores `internal/boardengine/boardtest`.
   - The guard against regrowth does not reach a package the record puts in scope, with 224 tier1 git calls.

7. **LOW, D3 (`internal/boardengine` skip bypass): already done in part.**
   - `skipenv.go` with `skipenv_test.go` already exists, so the skip-git and skip-push bypass may already be pure and tested.
   - D3 should say "fold" for it rather than imply a move.

8. **LOW, Constraints figures: `boardtest` is missing from the test-line figures.**
   - D8 asks for figures per package "and `boardtest`".
   - The Constraints list gives `boardtest` tier1 git calls but not its test lines, and the `internal/boardengine` 20611 count excludes the subdirectory.

**Claims attacked**
- D1, in-package pure functions: held, apart from the external-package detail (finding 4).
- D2, same words and same exported API, so `internal/slackcli` builds unchanged: held. D6 removes only `export_test.go` members, which no other package sees.
- D2, same read order: broken (finding 3).
- D3, `internal/creelcli` fold only: broken (finding 5).
- D3, `internal/boardengine` skip bypass as a move: weak (finding 7).
- D4, `*hubforge.Hub` never wrapped: held as a rule; review enforces it.
- D5, `internal/creelcli` single hub: broken (finding 2). `TestCreelCLI` subtests are serial (no `t.Parallel` in `cli_test.go`), so the break is shared state, not a race.
- D5, `boardtest` concurrency tests stay: held.
- D6 bound, a rule absent from the map keeps its test: holds only as far as review checks the map against the asserted cases. A flow named in the map may never assert the deleted case. Accepted as a review bound.
- D7 cap: held for the three package directories, broken for `boardtest` (finding 6).
- D8 figures: before source broken (finding 1).
- Constraint "creelengine and slackengine make no git calls": held (tier1 latest shows `git_calls` 0).
- Constraint "no budget exemption for these packages": held (`lym config gate --print` lists none).
- Scope "kits unchanged": held. The record changes no kit, and `boardkit` and `creelfake` stay as used.

**Tool calls**
- Package clauses of each package's test files, `TestCreelCLI`'s `newRig`, `CopyHub` and `t.Parallel` sites, and `RequireFixtureBuilderCap`'s walk. My context lacked the test package names, the subtest rig use and the cap's scan depth.
- `RequireFixtureBuilderCap`'s walk options, plus `Setenv` and skip-git use in the `internal/boardengine` tests. My context lacked whether the cap reaches subdirectories and where the skip bypass is already tested.
