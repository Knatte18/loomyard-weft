```yaml
lens: coverage
outcome: reported
```

Task: coverage lens over the plan, read-only.

1. **BLOCKING — card 22, Test Tier Purity.**
   - The new `tier0` test's "table of parsed sources: one failing source per kind of break" must hold `exec.Command` and `exec.CommandContext`. After card 21 it also holds the banned `spawn.Command`.
   - `TestTierPurity_UntaggedTestsSpawnNothing` matches raw text, string literals included, in every `tier0` test file. It fails any file that `allowedSpawners` does not list.
   - Card 22 lists no `cmd/lym#allowedSpawners` edit, and card 21 edits only `bannedTokens`. The scan therefore goes red at `darn-guards` and `finalize`.
   - Every sibling guard with such fixtures has an entry, for example `cmd/lym/spawnobservability_test.go`.
   - Evidence: `cmd/lym#allowedSpawners`, `cmd/lym#bannedTokens` (its comment: "Comment and string-literal mentions trip the guard too"), `cmd/lym#firstBannedToken`.
   - Fix: add an entry for the new file under card 22's `**Edit:**`.

2. **MEDIUM — D4 acceptance criterion (a scan fails on a module file that rewrites a JSON record outside the owner), cards 5 and 22.**
   - The JSON row of card 22 flags encoding only when the same file also calls `os.WriteFile`, `os.Create`, `os.CreateTemp`, `os.OpenFile` or `os.Rename`.
   - Card 5 gives the module a public-to-the-module `records.WriteFile(path, data, mode)`. A file that does `json.Marshal` and then `records.WriteFile` rewrites a record, drops its unknown keys and passes.
   - `policy.go` has exactly this shape after card 15.
   - The bound card 22 states names only encoding in one file and writing from another, so neither a test nor the stated bound covers this case.
   - Evidence: `internal/peerengine/policy.go:99-141` (`writePolicy`, `policyText`), and card 15's "the policy file and the setup script are written with `records.WriteFile`".
   - Fix: flag encoding together with `records.WriteFile`, with `policy.go` admitted and the reason given.

3. **MEDIUM — D7 (every repository-wide scan that holds a PATTERN rule covers the module), cards 21 and 23.**
   - No card carries the tree-sitter link guard. It enforces `PATTERN-test-speed`'s "Tree-sitter links" over `go list -test -deps … ./...` from the root, so it never sees the module's test binaries.
   - Card 23 calls its pair "the two guards that load packages instead of walking files", which misses this third one. Card 21's four exempted kinds do not name it either.
   - The compiler does not bar the import. The tree-sitter modules are in lym's `go.mod`, so card 2's version rule would also let the module require them.
   - Evidence: `cmd/lym/treesitterlink_integration_test.go:45`, `go.mod` indirect block (`github.com/tree-sitter/go-tree-sitter v0.25.0`).

4. **MEDIUM — D5 acceptance criterion (a lym scan fails on a non-test lym file importing the module's test support), card 21.**
   - D5 says lym's tests may import it and "no non-test lym file does". Card 21 admits every kit under `internal/testkit`, whose files are non-test files.
   - After card 14, `farmkit` is such an importer. The exemption is a narrowed criterion and appears only in card 21's Intent.
   - The overview's Shared Decisions do not record it as a departure, bounded to `farmkit` until `lymnet-farm-layer` moves it.
   - Evidence: `internal/testkit/farmkit/peers.go:93`, the `!inKit` condition in `internal/testkit#TestEnforcement_TestkitInvariant`.

5. **MEDIUM — D5 (the test main points `TMPDIR` and the state variables at the run directory, and sets hermetic git), card 4.**
   - None of card 4's tests asserts what `setEnv` or `hermeticGitEnv` set. `TestALeftProcessFailsThePackage` checks the exit, the stderr line, the process and the removal.
   - Dropping the `XDG_STATE_HOME`, `LYM_STATE_HOME` or `GIT_CONFIG_*` handling would break no planned test.
   - Card 3 then counts any package that calls `testmain.Main(` as hermetic, so the scan vouches for something nothing checks. Card 9's `gitstore` test cannot show it, since `environ` sets its own values.
   - Evidence: card 4's test list, `cmd/lym#TestHermeticGitEnv_GitSpawningPackagesHaveTestMain` as card 3 changes it.
   - Fix: add one assertion in `testmain_test` over the live environment.

6. **MEDIUM — card 19, a critical branch with no test: a nested module recorded whole through carried packages.**
   - `coversAllTargets` gains `key`, and `recordPass` uses it when carried and run packages together may cover a nested module.
   - If it expands the tier's own targets or directory instead of the nested module's, a partial nested pass is recorded whole. `wholeBase` then accepts that commit as a base, and unrun module code lies below it.
   - `TestGreenRun_WholeBase` builds entries by hand. The new `greenCarrySteps` step records both modules from whole runs, which takes the `EntryWhole` path and never reaches `coversAllTargets`.
   - Evidence: `internal/gatecore#EntryForPass` (`CheckWhole` only with `CarriedPackages > 0`), `internal/gatecli#greenRun.recordPass`.

7. **LOW — D4, "PATTERN-network-module (new) states the rule once".**
   - No card carries it. The overview explains this by its absence from the record's `## PATTERN changes`, and says only that no card adds it.
   - It does not say which later part does, so the decision is neither carried nor handed on by name.
   - Evidence: overview, "what-waits-for-later-parts".

No tool calls were made.
