```yaml
lens: code-affected-set
outcome: reported
```

I reviewed what the diff's changes force outside the lines they touch (lens code-affected-set). It leaves one member of an affected set wrong, at LOW.

**Per change, the set found and whether it is covered**
1. **Removed test symbols and template keys.** The diff removes the family-named registrations, `newQueueTemplate`, `beamUpWarningLine`, `pawlRecheckLines`, `refusalWays`, `sketchRefusedNotice`, `TestRowEntry`, the deleted ParentPush, TreeScope, LandingSeams and Autonomy tests, and the old `loomcli-*` keys. A search of the repository's `.go`, `.md`, `.yaml` and `.txt` files finds no reference left. The only hit, `TestBeamUpWarningLine`, is the new loomcore test. Covered.
2. **Commit subjects and notice texts moved to `loomcore`.**
   - `RunCommitSubject` gives the same words the `fmt.Sprintf` calls in `wiring.go`, `landingdeps.go` and `aheadwiring.go` gave.
   - `pullRequestRecordCommitter` now passes `slug`, which `landingdeps.go:592` sets to `seedSlug(l.WorktreeName)`, so the subject is unchanged.
   - `DropLandedPullRequestSubject`, `BeamYamlWithoutForkedAccountsSubject`, `ParentNoticeLine`, `SketchRefusedNotice` (now fed `refusal.Error()` where `%v` was used) and `BeamUpWarningLine` keep their words.
   - The tests that read them (`recordsfamily_beam_test.go` and the readsfamily subject assertions) still match. Covered.
3. **`LandRecheckLines` and `RefusalWays` replacing `pawlRecheckLines` and `refusalWays`.** The only caller is `pawlRecheck` (`pawlwiring.go`, diff 007:488-503). The words and line order are unchanged and the loomcore rows carry the old cases. Covered.
4. **New ref helpers (`LocalBranchRef`, `OriginTrackingRef`, `FirstParentRevision`).** `landingdeps.go` takes them up. One reader in the four D5 files still spells the local-branch ref by hand (finding 1). Not covered.
5. **New loomcore files against `PATTERN-leaf-packages`.** That entry says loomcore imports only the standard library and does no I/O (`pattern/PATTERN-leaf-packages.md:191-194`). `aheadreads.go` adds `encoding/json`, which is standard library and does no I/O, and the package `doc.go` still fits. Covered.
6. **`waitForFixtureProcessesToExit` now waits on a ticker channel.** `internal/testkit/costkit/costkit.go:14` says a channel receive goes uncounted, so the comment at `smoke_helpers_test.go:443` holds. `fixtureprocesses_integration_linux_test.go:24-53` calls the helper directly and copies no hub. Covered.
7. **`copyHubTemplate` as the only copy path.** The only `hubforge.Copy*` call is `smoke_helpers_test.go:402`. Fixtures that used to register their own cleanup (`bootstrapheal`, `resumerefusal`, `hubevents`, `newBadReedUpFixture`) now get it through the helper. Covered.
8. **`providerlessPairsRegistration` and the flow pairs.** Its Build is a plain `hubforge.AddPair` per slug (`smoke_helpers_test.go:87-104`), so adding the flow pairs to the copy builds the same pairs. The doc's claim about serial adds still holds, since the flow test adds them before its subtests. Covered.
9. **File-length ratchet.** `cmd/lym/filelength_test.go` sets 1611 and 1160, and `wc -l` gives the same. Covered.
10. **Research study (`PATTERN-research-preamble`).** The report preamble's outcome and the index entry in `docs/research/README.md` both carry the new outcome, and their content agrees. Covered.
11. **File headers and step lists in the changed test files.** The header and order comment of `wiringfamily_pairhub_test.go` match its `t.Run` steps, the drift verdict step `DriftVerdictRendersTheScopeRecord` included, and "Three steps take a hub of their own" matches the steps. The headers of the pairbudget, treescope, readsfamily, parentpush and queue files match their contents. Covered.
12. **Commit trailers.** No `Pattern-Departure:` trailer appears. The `Loosened-Check:` trailers of `4f384ace8`, and the restated `PairSlugOfAnswersEachWorktree` trailer of `98880ef57`, fall under the parent's ruling on F2. The commit messages match the diff. Covered.
13. **Declared PATTERN changes.** The directive declares none, and the diff touches neither `PATTERN.md` nor `pattern/`. Nothing to check.

**Findings**
1. LOW · consistency · `internal/loomcli/pawlwiring.go:212`. The diff adds `loomcore.LocalBranchRef` and moves every `"refs/heads/" + branch` in `landingdeps.go` onto it, but `pawlwiring.go:212` keeps `beam.HeadHoldsCommitsNotIn("refs/heads/" + origin.ParentBranch)`. One of the four D5 files still builds the ref name by hand beside the helper meant to own it. Evidence: grep of the four wiring files for `"refs/`; `internal/loomcore/landingreads.go:6-8`. Fix: call `loomcore.LocalBranchRef(origin.ParentBranch)`.

**Tool calls**
1. Grep of the repository for the removed identifiers and template keys: the manifest had no search for references left outside the diff.
2. Reads of `costkit.go`'s sleep-sampling note, `fixtureprocesses_integration_linux_test.go`, the builder-cap test and `smoke_helpers_test.go:425-470`: needed to check the ticker wait against the cost counter and the test that pins it.
3. Grep of `PATTERN-leaf-packages.md` and `cmd/lym` for `loomcore`, and of loomcore for `encoding/json`: the manifest's read of the leaf-packages file was cut off.
4. Read of the `internal/loomcore` section of `PATTERN-leaf-packages.md`: needed for loomcore's allowed import set.
5. Read of `smoke_helpers_test.go:84-135` and a grep for `NewHub`/`SharedHub`: needed to confirm that adding the flow pairs to a copy matches the template's Build.
6. Grep of the `t.Run` steps and drift mentions in `wiringfamily_pairhub_test.go`: needed to check its header and order comment against the steps that remain.

No throwaway repository was created.
