```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each change's callers, docs, comments, rule documents and commit trailers.

**Per-change affected set**

- **Removed production helpers** (`pawlRecheckLines`, `refusalWays`, `beamUpWarningLine`, `sketchRefusedNotice`) and their tests (`TestPawlRecheckLines`, `TestBeamUpWarningLine`, `TestRowEntry`): nothing outside `_lym`/`.lym` still names them. The only hit is the new `loomcore` `TestBeamUpWarningLine`. Covered.
- **Removed registrations and templates** (the family-named `*Registration`, `newQueueTemplate`, the `loone`/`batch`/`bisect`/`indexRow` templates, `wiringBackendPairShape`, `recordsLandingBeam`): no stale reference in code, `PATTERN.md`, `pattern/` or `cmd/`. The remaining hits are in `docs/research` measurement data (tsv and json), which is a record of a past run and stays as it was. Covered.
- **`copyHubTemplate` registers `waitForFixtureProcessesToExit`:**
  - `hubforge.Copy*` is now called only in `smoke_helpers_test.go:402`.
  - The direct calls to `waitForFixtureProcessesToExit` left are `fixtureprocesses_integration_linux_test.go:53`, which pins the cleanup, and `smoke_test.go:180`. The second is registered on purpose so it runs after the tmux kill; its comment says so.
  - The ticker wait matches `costkit.go:14`, which says a channel receive is no sleep.
  - Covered.
- **New `internal/loomcore` files:**
  - They import only the standard library, which `PATTERN-leaf-packages.md:191-194` and `loomcore/doc.go` require.
  - Every exported function has a production caller in the four wiring files, which `PATTERN-test-only-code` requires.
  - Covered.
- **Ratchet entries** in `cmd/lym/filelength_test.go` (1611, 1166): they equal `wc -l` of `wiring.go` and `landingdeps.go`. Covered.
- **Research report outcome and its index entry**: both carry the same added text, which `PATTERN-research-preamble` requires. Covered.
- **Commit subject of the pull request record** (`RunCommitSubject(..., slug)`): `slug` is `seedSlug(l.WorktreeName)` at `landingdeps.go:598`, so the subject is unchanged. Every other subject and notice keeps its words. Covered.
- **Header comments of the changed test files**: they match their steps. For example, the `wiringfamily_pairhub_test.go` header lists the drift verdict, and that step still runs at line 152. One exception is finding 3 below.
- **Declared PATTERN changes**: the directive declares none, and the diff edits neither `PATTERN.md` nor `pattern/`. Covered.
- **`Loosened-Check:` trailers on 4f384ace8**: see findings 1 and 2.

**Findings**

1. **MEDIUM, class `decision`.** Location: commit 4f384ace8, its `Loosened-Check:` trailers.
   - The three trailers give rule reasons as their cause, such as "no allowed entry injects the tent" or "a direct pairSlugOf call is no allowed entry". None gives a measurement.
   - D9 in the answer key asks for these removals, and no reachable figure names a cause. So the rubric files this as `decision`: leave the removals in place and defer the finding to the run's parent.
   - Evidence: `git log` of the range, the body of 4f384ace8.

2. **LOW, class `consistency`.** Location: commit 4f384ace8, its trailer `Loosened-Check: PairSlugOfAnswersThePairAndNotThePrime`.
   - The trailer names a check that does not exist at the review base. 3c978b4f6 added that name inside the range.
   - The base check that was loosened is `PairSlugOfAnswersEachWorktree`, and no trailer names it. A trailer excuses only the check it names.
   - Evidence: `git show b8263aaa:internal/loomcli/wiringfamily_pairhub_test.go:81`, and `git log -S` shows only 3c978b4f6 and 4f384ace8.

3. **NIT, class `consistency`.** Location: `internal/loomcli/wiringfamily_pairhub_test.go`, the doc comment of `TestWiring_SeamsReadConfigAndRecordsOverAPairHub`.
   - The comment says "Two steps take a hub of their own": the risk budget that follows the change, and the owner verdict.
   - `WebsterParentBranchReadsThePairsOriginRecord` also runs on a hub of its own, a fake temp hub, so three steps do.
   - Evidence: `wiringfamily_pairhub_test.go:264` and `:294-295` (`hubLocation(t, "pair", ".")`), and `hubfixture_helper_test.go:96-98`.

**Tool calls**

1. A grep across the repository for the removed symbol, registration, key and test names. My context showed only the diff, not what else still references them.
2. A grep for `waitForFixtureProcessesToExit` and `hubforge.Copy*` calls, sleeps, and docs naming the changed tests. I needed the callers outside the diff.
3. A read of `smoke_test.go:168-184` and the comments of `fixtureprocesses_integration_linux_test.go`. This was to judge the second cleanup registration, which the diff does not show.
4. `git log -S` and `git show` at the base, to check that the trailers' check names exist at the review base.
5. A list of the `t.Run` steps in `wiringfamily_pairhub_test.go`, to check the header comment against the steps the diff left out of view.

I created no throwaway repository.
