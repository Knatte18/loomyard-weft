# Card 20 — codex-cut

**Edit:**
- `internal/shuttleengine/codexengine#`
- `docs/research/no-fake-other-modules/shuttle-reed.md`

**After:**
- `9-root-cut`
- `13-claude-hook-table`
- `14-claude-cut`
- `15-codex-rig`
- `16-codex-slice-rule`
- `17-codex-sandbox-rule`
- `18-codex-prepare-flow`
- `19-codex-hook-table`

**Intent:**
Cut `codexengine`'s narrow tests (D6) from the redundancy report, one card for the package, as card 9 does for the root package, then take D7's after figures.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/shuttleengine/codexengine -out .scratch/redundancy-codexengine-before.md`, with the tags the overview's `## Shared Decisions` gives.
2. Delete each listed candidate whose rule a kept row or flow holds: `TestSliceReason`, `TestSandboxProbeAnswer`, `TestRunSandboxProbe`, `TestPrepare_Launch` or `TestHookCommands_RunUnderSh`; otherwise its case becomes a row of the kept test.
   Delete too each test that re-checks a lower package's answer, such as `internal/shellguard`'s rows or `internal/configengine`'s layering, pins static wording, or exists for one past finding that guards nothing critical.
   A test carrying `//testtiming:keep` is judged like any other.
   `TestPrepare_ReadiesHome`, `TestPrepare_WritesTheManifest` and `TestPrepare_InstructionFiles` are judged against the flow card 18 widened.
3. Keep `TestInstalledGuards_CoverEveryRow`, any `tier3` contract test the package holds, and every case that guards something critical as a row.
4. Delete every helper in `fixture_test.go` and every fixture nothing reads after the cut.
5. Run the report again, with the same tags and `-out .scratch/redundancy-codexengine-after.md`, as the proof.
   When it shows a block that no kept test covers and a deleted test covered, restore that case as a row of the kept test holding its rule, or restore the test, and run the report again until no such block is left.
   The change description's `codexengine` list names, per deleted test, the row or flow holding its rule and the kept assertion that fails on its break, or the reason it guards nothing.
6. Update the `codexengine` rows of `docs/research/no-fake-other-modules/shuttle-reed.md`, and any comment naming a test, helper, fake type or fixture card 15 moved or a card removed (D8): for example the rows citing `guards_run_test.go` and `hookrun_test.go`, and `fakeUserSetupSource`, now cited at `fixture_test.go`; the inventory's verdicts and preamble stay.
7. After this card's commit, the last change to the four packages, run `lym gate test --tier 1 --no-carry --host local` over `./internal/shuttleengine`, `./internal/shuttleengine/claudeengine`, `./internal/shuttleengine/codexengine` and `./internal/shuttleengine/bashlookup` (D7, with the parent's recorded F2 decision).
   It counts only when it passes with no failed package.
   A failing call is fixed in the package and test it names, then run again; only a passing call is read.
   Read each package's `tier: 1` `latest` git calls and processes from `lym gate report --slug test-cut-shuttle`'s `package_costs`, with the call's `tier_runs` entry as evidence, and the test lines and top-level tests other than `TestMain` by `wc -l` and `grep '^func Test'`, for the change description beside the overview's before figures.
   The `claudeengine` and `codexengine` process counts are not above their before figures;
   a count above its figure goes back to the hook table of card 13 or 19, whose rows are cut to one started command each, and the call is run again.
   Any later change to the four packages, by a review fixer included, makes these figures stale: the call is repeated after the run's last such change, and only that call's figures count.

The package ends with fewer test lines and fewer top-level tests than its base figures in the overview.

**ImpactSummary:** Test-only across `codexengine`'s `_test.go` files, plus inventory wording; production code is untouched.
