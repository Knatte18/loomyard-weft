```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each output, symbol, fixture shape and comment the diff changes, I checked who calls, reads or asserts it and whether the diff left any of them wrong.

**What each change touches, and whether it is covered**

- **Moved loomcli helpers** (`beamUpWarningLine`, `pawlRecheckLines`, `refusalWays`, `sketchRefusedNotice`, `rowEntry`'s body): a repo-wide search finds no reference to the removed names in Go or docs. Their tests moved to `loomcore` (`TestBeamUpWarningLine`, `TestLandRecheckLines`, `TestRowEntryIndex`, `TestSketchRefusedNotice`). Covered.
- **Refusal and notice words moved to `loomcore`**: the texts of `LandRecheckLines`, `SketchRefusedNotice`, `BeamUpWarningLine`, `DropLandedPullRequestSubject`, `BeamYamlWithoutForkedAccountsSubject`, `RunCommitSubject` and `ParentNoticeLine` match the removed literals word for word.
  - The PR-record subject now takes `slug`, which is `seedSlug(l.WorktreeName)` at `landingdeps.go:598`, so it is unchanged.
  - `internal/loomengine/config_test.go:1256` asserts the "run records checkpoint" subject, which the diff leaves alone.
  - PATTERN-refusal-way-forward holds. Covered.
- **Renamed or folded hub registrations** (the await, wired-pair, flow, history-pawl, reads-pair, reads-beam-landing, wiring-beam, tree-scope, records-beam, pusher-prepush and queue templates, `newQueueTemplate`, `wiringBackendPairShape`): no stale reference in code. The only hits for `TestLandingDeps_SeamsOverABeamHub` are in the study's `tests.tsv` and `git-processes.tsv`, which are measurement records and exempt. Covered.
- **Every hub copy goes through `copyHubTemplate`**: the only `hubforge.Copy*` call left is `smoke_helpers_test.go:402`.
  - The `waitForFixtureProcessesToExit` registrations that would have duplicated it are gone from `bootstrapheal`, `resumerefusal`, `hubevents` and `newBadReedUpFixture`.
  - The call left at `smoke_test.go:180` is the deliberate order-of-cleanups registration in `registerHubServerTeardown`. Registering it twice is harmless.
  - `fixtureprocesses_integration_linux_test.go:53` still drives the cleanup directly. Covered.
- **The cleanup now waits on a ticker channel**: the new comment says the sleep sampler counts none of it. `internal/testkit/costkit/costkit.go:13-14` states that a channel receive goes uncounted, and the sampler matches only `[sleep` in goroutine headers (`costkit.go:101`). Covered.
- **File-length ratchet** (`cmd/lym/filelength_test.go`): `wiring.go` has 1611 lines and `landingdeps.go` 1166, equal to the new entries. Covered.
- **PATTERN-leaf-packages**: the new `loomcore` files import only `encoding/json`, `fmt`, `slices` and `strings`, matching `internal/loomcore/doc.go:1-4`. Covered.
- **PATTERN-research-preamble**: the diff updates the report's preamble `outcome` and its index entry in the same change and leaves the rest of the report alone. The index entry does not open with a status word and the report stays `acted-on`. Covered.
- **PATTERN-test-only-code**: every new `loomcore` function has a production caller in `wiring.go`, `landingdeps.go`, `aheadwiring.go` or `pawlwiring.go`. The production helpers whose direct test callers were removed are still reached from production wiring. Covered.
- **PATTERN-code-conventions**: `LocalBranchRef` and `OriginTrackingRef` wrap git's own namespace prefixes, which the code base repeats in many places (`fabricengine/parenttips.go:45`, `beamcli/deps.go:445`). These names do not go stale, so no finding.
- **Declared PATTERN changes**: the directive declares none and the diff touches no `PATTERN.md`. Nothing to check.
- **Commit messages and departures**: no commit in `b8263aaa..HEAD` carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The messages describe their commits' hunks. Covered.
- **Doc comments of tests whose rows the diff deleted**: not covered; see the findings below.

**Findings**

1. LOW, consistency, `internal/loomcli/landingdeps_test.go:411-412`.
   The doc of `TestParentLockDeps_PauseAfterTheWaitingRowEndsTheWait` still promises rows for "pause_after naming another row" and "false with only pause_requested set". The diff deleted both rows; the table now holds only "no condition" and "pause_after naming the waiting row" (diff piece 006, lines 433-436). The comment no longer describes what the test checks.
2. LOW, consistency, `internal/loomcli/wiring_commitstatus_test.go:419-423`.
   The doc of `TestPlanCommitPathspec` still says "Plan-Write's rotation archiving a run record under the plan also adds it. The moved-from deletions and the archive then land in one commit." The diff deleted the archive and tracked rows, and the test now answers tracked as false for every row (diff piece 010, lines 476-527). The archive case it describes is no longer exercised here; it lives in `loomcore` `TestStagesImplementerDirectory`.
3. NIT, consistency, `internal/loomcli/wiringfamily_serial_test.go:31`.
   The diff edited this doc comment (line 30) but left "Its hub shape is the one-pair hub." Everywhere else the diff renamed that fixture to "the pair hub", which `wiringPairHub` now copies through `pairHubRegistration` (line 38).

**Tool calls**

1. A repo-wide grep for the removed and renamed symbols and stale fixture names, because the context held no search outside the diff.
2. `costkit.go`'s sleep-sampling doc, the call sites in `fixtureprocesses_integration_linux_test.go`, the serial test's copy line and `pattern/PATTERN-research-preamble.md`, to check the ticker comment, the D2 cleanup pin and the preamble rule.
3. A grep for git ref-prefix literals plus `pattern/PATTERN-leaf-packages.md` and `PATTERN-code-conventions.md`, to judge the new `loomcore` ref helpers and imports against those rules.
4. The doc comments of `TestStatusCommitPathspec`, `TestPlanCommitPathspec` and `TestParentLockDeps_PauseAfter…`, plus every `waitForFixtureProcessesToExit` caller, to check docs that describe the deleted rows and any duplicate cleanup.
5. `smoke_test.go:168-184`, to see what the second cleanup call is for.

I created no throwaway repository.
