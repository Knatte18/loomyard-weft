```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: what the diff's changes force outside the lines it touches. I found nothing the diff leaves wrong.

**Per change, the set found, and whether it is covered**

1. **`holdcheck_integration_test.go` deleted; `TestHubHoldCheckDeps_DropBoltHoldLeavesNoBoltHoldEntry` and `TestHubHoldCheckDeps_FilledSeamsNameTheRerun` removed.**
   - Set: references to the file or test names in tracked files, and the research docs.
   - Outside `docs/research` and `_lym/reviews`: no reference (`git grep`, no output). Covered.
   - `docs/research/no-fake-other-modules/loom-landing.md:166` names `holdcheck_integration_test.go`. This is a dated inventory: `docs/research/no-fake-other-modules.md:15` says it was read from the tree at `248543129`. The diff neither acts on nor declines its `holdCheckFixture` verdict, so PATTERN-research-preamble asks for no update. Covered.
   - The `docs/research/speed/*` reports and TSV/JSON files name the deleted tests. They are measurement reports, which the prose rules exempt. Covered.
   - The helpers the old file used still have their definitions in the package (`subjectDir` `check.go:137`, `checkRecordName` `check.go:44`, `fixLimitLineOpening` `fixloop.go:47`, `failedRecord` `fixloop_test.go:127`). Covered.
2. **Three tests removed from `adopt_integration_test.go` (`TestCommand_RunsFromABeam`, `TestCommand_HereAdoptsTheSubjectOfItsWorktree`, `TestCheckCmd_FromABeamExitsZeroWhileOneRuns`) and five imports dropped.**
   - Set: references to the names (none live, per the grep above), and the file header.
   - The header (lines 1–2) describes only the two-clone takeover that remains. Covered.
   - The imports the remaining code needs are kept. Covered.
3. **New `beamhub_integration_test.go` in the internal package `adoptcli`.**
   - Set: PATTERN-test-isolation (`TestMain`), PATTERN-test-only-code, PATTERN-test-speed (test count).
   - `testmain_test.go` is itself `package adoptcli` (line 6), so the new file runs under the package's one `TestMain`. Covered.
   - Top-level tests go from 25 to 21 counting `TestMain`, or 24 to 20 without it, which matches the summary. No baseline raise is needed. Covered.
   - `PATTERN-cli-cobra.md:81` lists the packages `adoptcli` calls. The new file is a test, so that list is unaffected. Covered.
4. **`TestReadDeployState` builds one shared hub and runs its rows in order.**
   - Set: callers and docs of `ReadDeployState`, and `seedLandingConfig`.
   - Production code and helper signatures are unchanged. The file header (lines 1–2) still holds. Covered.
5. **Commit message of `380589f9e`.**
   - Its claims (five tests become ordered steps of `TestBeamHubFlow`, the deploy rows share one hub, only test files change) match the diffstat.
   - It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no assertion is widened and no bug is fixed. Covered.
6. **Declared PATTERN changes:** the directive declares none, so there is nothing to check. Covered.

**Findings:** none.

No throwaway repositories were created.

Tool calls:
- `git grep` with the `:!` pathspec form: it failed on the pathspec. It also read `testmain_test.go`'s package line and searched `pattern/`, which my context lacked.
- `git grep` with `:(exclude)`: searched tracked files outside `docs/research` and `_lym/reviews` for the deleted file and test names. The step 1 grep covered only `.md`, `.go` and `.yaml` files.
