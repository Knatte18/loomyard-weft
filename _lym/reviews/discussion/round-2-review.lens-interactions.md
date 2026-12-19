```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked every pair of the record's decisions that act on the same state, and each acceptance criterion against the decisions it touches.

**Pairs checked**

- D2 × D4 (farmserve families vs. cited real-mode tests): broken for `TestACallerOfAnotherBuildIsGrantedNoRun`; see F-I2.
- D2 × D8, background clause moved into a row: held for unnamed credits such as the probe's root row and the namespace tests. For named tests D5's keep rule wins, so D8's rewrite never fires on them.
- D4 × D5 Kept (one case per cited clause, through the real mode, vs. kept under name): held for `TestOwnUserModeRefusesAMachineThatLacksItsNeeds`. The real-mode case pins the kernel refusal, and the D2 row pins the mapping, which are different behaviours.
- D2 shared-release family × D4 `TestAFarmUserServerTakesOnlyAVerifiedNewerSharedRelease`: held, since round 1's fix dropped the family from D2.
- D3 × D4, farmserve rigs (unconstrained tier0 rig vs. `_linux` tier1 files using `awaited`): held. D3 asks for separate files per tier, not exclusive use.
- D3 build-constraint bound × `starthost_test.go` (unix): held.
- D5 keep rule × D6 keep-marked wiring fold: held in substance. The D6 criterion makes the fold mandatory, where D5 allows a keep test to stay apart; see F-I3.
- D6 two-way `//lym:` marker rule × the fold set: held. No fold-set test carries a `//lym:` marker; only `clitree_test.go:321` and `filelength_test.go:102-103` do, and both stay apart.
- D6 `TestCLITree_EveryCommand` kept serial "since it calls t.Chdir" × the wiring table: the reason is inconsistent; see F-I4.
- D6 `TestFileLength_FailuresNameTheFix` stays × D8 ratchet lowering: held. The table asserts over `fileLengthFailures`, not the list's entries.
- D2 new production file × D8 filelength ratchet × the `PATTERN-file-length` constraint: held.
- D2 bound (no wait loop) × D8 daemonwakeups list: held.
- D2 tables × D1 criterion (no more top-level tests) × the `test-growth-guard` constraint: held, since D2 joins an existing test where one exists.
- D7 before-measurement ordering × Notes (rig card first) × D3: held. The note puts the `--no-carry` call before the first card.
- D7 after-measurement × carried passes: held. A carried record adds no `PackageCosts` (`report.go:328-332`), so the `measured` check would expose a carried "after" call.
- Added entry (redundancy-report deletion) × D5 Kept, D6 guards and D4 cited trims: broken; see F-I1.
- Added entry ("report after the cut is the proof") × the `Review: D5` criterion (per-package list naming each deleted test's holder): broken; see F-I1.
- D5 Deleted ("re-checks a lower package's answer") × D4 cited cases (pin, serial): held. D5's list names no `lymrelease`.

**Findings**

**F-I1 — MEDIUM, consistency, `_lym/discussion/decision-record.md:205-209` with D5 (`:140-149`) and D6 (`:157-162`)**
- **Summary:** The added entry tells the coder to delete every test the redundancy report lists whose rule a kept row or flow holds. D5 Kept and D6 keep certain tests under their names whatever covers them, and the record never says that the Kept set is exempt from the report-driven deletion.
- **Evidence:** The report's candidate list leaves out only keep-marked tests (`cmd/testtiming/redundancy.go:124`, `v.candidate && v.keep == ""`). A cited tier0 test without a keep marker is judged and can be listed once D2's row holds its rule:
  - `TestACallerOfAnotherBuildIsGrantedNoRun` (`lymnet/farmserve/update_test.go:126`, cited at `pattern/PATTERN-lym-release.md:34`);
  - `TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub` (`connection_test.go:31`);
  - `TestFarmReleaseRecords` (`release_test.go:69`);
  - `TestProbeMachine` (`probe_test.go:21`).
- **Second conflict:** The entry calls the post-cut report "the proof that no deleted test was the only holder of a rule". The report cannot see a deleted test, and the `Review: D5` criterion (`:252`) asks the change description to name each deleted test's holder.
- **Fix:** State in D5 that the redundancy list is read minus D5's Kept set and D6's guards and rule tables. State that the change description's per-package holder list stays the proof the `Review: D5` criterion checks.
- **Tags note (outside this lens):** The entry's `-tags integration,tmux` replaces the default `tier0,tier1,tier2` (`redundancy.go:19,61-69`). No file in the six packages carries those tags, so whether the report judges any tier1 flow is unresolved.

**F-I2 — MEDIUM, design, `_lym/discussion/decision-record.md:60` (D2 farmserve lease/update family) with D4 (`:105-106`)**
- **Summary:** D2 moves "which caller is refused or closed for another build, a pending update…" into a new pure `tier0` table. D4 keeps the cited `tier0` test `TestACallerOfAnotherBuildIsGrantedNoRun` beside it, "trimmed to the rule its background cites", which is the same rule.
- **Evidence:** That test's rows (`update_test.go:126-200`) are the another-build refusal and the refused pushes (other key, lower serial, refused serial), over `callerPair`/`connectionOn` at `tier0`. The kept test and the new row would cover one behaviour twice. Round 1's fixer dropped D2's shared-release family for exactly this defect, but did not apply the fix here.
- **Fix:** Either leave the another-build refusal out of D2's lease family, so the cited test keeps it, or put its cases as rows in that named test, per D2's "rows join that test" clause at `:78`.

**F-I3 — LOW, consistency, `_lym/discussion/decision-record.md:255` (D6 criterion) with D5 (`:151-152`)**
- **Summary:** D5 lets a keep-marked test stay apart when the one keep reason cannot name what it pins. D6's criterion requires all seven keep tests to fold into the one table, with one `//testtiming:keep` line, so the criterion makes D5's way out unreachable.
- **Evidence:** `decision-record.md:152`, `:166-167` and `:255`; `internal/testcover/keep.go:58` keeps one reason per top-level test.
- **Fix:** Word the criterion as "each keep-marked test of the fold set is folded under the table's one keep reason or stays apart under its name".

**F-I4 — LOW, consistency, `_lym/discussion/decision-record.md:168` with `:164-165`**
- **Summary:** D6 keeps `TestCLITree_EveryCommand` apart "since it calls `t.Chdir`". The wiring table D6 builds must itself hold rows that call `t.Chdir` and `t.Setenv`, so that reason does not tell the clitree walk apart from the table. Mixing those rows with the parallel tests of the same table is the open design point.
- **Evidence:**
  - `t.Chdir`: `main_test.go:46` and `exitcode_test.go:38,106`.
  - `t.Setenv`: `main_test.go:65` and `exitcode_test.go:136`.
  - `t.Parallel`: `main_test.go:123,164,204,241`, `shortcuts_test.go:66` and `jsonhelp_test.go:180`.
  - `exitcode_test.go:43` says `run()` rewrites package-global flag state, so its rows must not run in parallel.
- **Fix:** Rest the clitree exception on the `pattern/PATTERN-cli-cobra.md:27-28` path citation alone. State that the wiring table runs serially, with no `t.Parallel` on the table or its rows, since some of its rows call `t.Chdir` and `t.Setenv`.

Tool calls:
1. `cmd/testtiming` file list, its redundancy and keep lines, and `PATTERN-test-speed.md:430-460`, to see what the added entry's report lists. The manifest did not cover the redundancy tool.
2. `redundancy.go:59-78,118-135` and a search for `integration`/`tmux` build tags in the six packages, to check the candidate filter and the entry's tags.
3. `tiergate` and `resolveTags`, to see how tags select tiers. The manifest did not include `tiergate`.

No throwaway repositories were created.
