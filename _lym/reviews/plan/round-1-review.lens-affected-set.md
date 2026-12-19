```yaml
lens: affected-set
outcome: reported
```

Task: the affected-set lens. For each card's change, I found what reads or asserts it outside the card, and which cards cover that set.

**Per change: the set found and the cards that cover it**

- **Card 1** (new leaf `webstercore`, `wayForwardSteps` delegates)
  - Set: `pattern/PATTERN-leaf-packages.md`, the package tree in `docs/overview.md` (line 380 has the `loomcore` line), the callers of `wayForwardSteps` inside the engine, and the engine's `TestWayForwardSteps`.
  - Covered by card 1 and card 15 step 2.
  - No guard in `cmd/lym` or `internal/testkit` lists the core packages, so the new leaf needs to join none (searched for `loomcore` and `fabriccore`).
- **Cards 2–8** (engine rule moves; signatures, error types and words unchanged)
  - Set: the engine's own callers, plus `shedfake` and `envkit`, which use only exported API that stays.
  - The `//lym:seam internal/websterengine#Config|Geometry|RenameTooling|RunDeps` markers in `internal/loomcli`, `internal/battencli` and `internal/testkit/envkit` reflect over structs no card changes.
  - Covered.
- **Cards 6 and 7** (ratchet)
  - Set: `cmd/lym#fileLengthRatchet`. Covered by cards 6 and 7.
- **Cards 9–10** (CLI rule moves)
  - Set: callers inside the package only. Covered.
- **Card 15** (engine cut: tests, fakes, fixtures, exports, `doc.go`)
  - Set: `internal/websterengine/doc.go`, `docs/research/no-fake-other-modules/webster-shed.md`, `docs/research/no-fake-other-modules.md` and its index entry in `docs/research/README.md`.
  - A search for every engine test name in `pattern/`, `PATTERN.md`, `contracts/`, `cmd/`, `internal/` and the top-level `docs/*.md` finds no reference outside the package. `docs/benchmarks/*` and the dated research reports are measurement records and exempt.
  - The `fakeGit` names in `internal/weaverengine` are that package's own.
  - Covered by card 15.
- **Card 21** (CLI cut)
  - Set:
    - `pattern/PATTERN-run-fsm.md:43`, `pattern/PATTERN-tent-exits.md:75`, `pattern/PATTERN-tent-git-writes.md:171`
    - `cmd/lym/cwdmutation_test.go:30`, `:50`
    - `cmd/lym/pathrules_test.go:59`
    - the CLI rows of `webster-shed.md` (lines 12, 42–45, 50)
    - `internal/webstercli/doc.go`
  - All targeted by card 21. Two members are only partly covered (findings 1 and 2).
- **Card 21** adds the rig and flow files to `cwdMutationSubjectFiles`
  - Set: that list's contract, per the `cwdmutation_test.go` header and its "migrated onto the clihelp.ExecuteIn seam" reason. Card 16's `cliRig.run` conflicts with it (finding 2).

**Findings**

1. **MEDIUM, consistency.** Location: `_lym/plan/21-cli-cut.md` step 7 (`cmd/lym#pathRules`), with cards 19 and 21 step 5.
   - The `pathRules` comment says the proof that a production call site passes the right root also lives in "the subpath-anchored PersistentPreRunE case in internal/webstercli/verbs_test.go".
   - Card 21 step 5 deletes `seedPersistentPreRunFixture`, and step 7 only rewords the comment to name "the test that holds it after the cut".
   - No flow card (17–20) plans a subpath-anchored PersistentPreRunE step. Card 19's nested depths are `fabricSync` commits, not the pre-run's anchoring of the plan directory.
   - So no test is named to hold the proof, and the comment may have nothing true to point at.
   - Fix: add a subpath-anchored pre-run step to card 19's `TestWiringFlow`, and have card 21 step 7 name it. Or have card 21 keep the case and say so.
   - Evidence: `cmd/lym/pathrules_test.go:59`; `internal/webstercli/verbs_test.go:1720` (`seedPersistentPreRunFixture`); cards 19 and 21 text.
2. **LOW, consistency.** Location: `_lym/plan/21-cli-cut.md` step 7 (`cmd/lym#cwdMutationSubjectFiles`), against `_lym/plan/16-cli-rig.md` (`cliRig.run`).
   - The guard's subject set holds files that "must drive its module through clihelp.ExecuteIn at an explicit cwd", and each entry gives that as its reason.
   - Card 16's `run` executes verbs with `clihelp.Execute`, which seeds no cwd. Card 21 adds `broadrig_test.go` and the flow files to the set.
   - The scan only checks for chdir tokens, so it passes, but the added entries would state a false reason.
   - Fix: have card 16's `run` use `clihelp.ExecuteIn` at the pair's worktree, or give card 21's added entries a reason that holds.
   - Evidence: `cmd/lym/cwdmutation_test.go:1-4`, `:30`; `internal/clihelp/exec.go:206`, `:230`.

Tool calls:
1. Grep for every engine and CLI test name outside the two packages: the manifest only searched by path and a few names.
2. Grep for `fabriccore`/`loomcore` package lists, and for fake and fixture names outside the packages: to find guards the new leaf must join and other mentions of deleted fakes.
3. Narrower grep in `cmd`, `tools`, the test kits and `docs/overview.md` for core-package lists: call 2's output was cut short by import lines.
4. Read `cmd/lym/pathrules_test.go:50-66`, and searched yaml, json, toml and txt files for webster test paths: the manifest had only the one comment line and no non-Go config files.

No throwaway repository created.
