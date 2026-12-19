```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, file or invariant, then checked the acceptance criteria and constraints against the decisions they touch.

**Findings**

1. MEDIUM, D6 against D5 and `PATTERN-test-speed`'s `//lym:only` markers: folding the wiring tests into one `tier0` table can drop a test's gate-key marker or spread it to rows that lack it.
   - D6 folds `cmd/lym/clitree_test.go` with `main_test`, `exitcode`, `jsonhelp` and the shortcut and pre-run tests into one `tier0` table.
   - `TestCLIForm_EveryCommand` sits in `cmd/lym/clitree_test.go`, carries `//lym:only card batch webster webster-fix darn-write code-burler-fix harden-burler-fix harden-live pr-review adopt darn-guards finalize`, and `pattern/PATTERN-test-speed.md` names it.
   - D5's keep-by-name rule keeps the name but says nothing about the marker.
   - D6's bound, that every guard keeps its checks, covers `//lym:guard` tests only, not marked wiring tests.
   - Fix: D6 states that a folded test's `//lym:only` or `//lym:watch` marker stays on the kept test. A fold never carries a marked test's cases into an unmarked table or the reverse, so the set of gate keys that run each case stays the same.

2. MEDIUM, D6 against D5: the record does not say which name survives a fold of scanner self-tests that are themselves cited.
   - D6 folds each scanner and its reference test into one table, for example `gitkitspawn` with `gitkitspawnreference`.
   - D5 keeps every test a doc names, and only ten of `cmd/lym`'s 113 tests are uncited. So most of the self-tests D6 folds are probably cited by name.
   - The pair can only hold if the table takes a cited name and the other cited names stay as tests. D6 never says so.
   - D6's acceptance criterion ("each folded scanner table holds the cases") can pass while a D5-named test is deleted. Only D5's criterion catches that.
   - Fix: D6 names which test each scanner table is kept under. Where both tests are cited, both stay, or the doc citation moves under D8.

3. MEDIUM, D2 and D4 against D1's acceptance criterion for `internal/driftengine`:
   - The record keeps the package's pure table tests (D2 says only their tests fold) and `TestDriftVerify` (D4).
   - It adds a table test per moved family (D2), four producer flows and two `tier1` flows (D4).
   - D1 still requires fewer top-level tests than the merge base's 49.
   - Without a stated set of deletions that outnumber the additions, D1 can fail on the decisions' own output.
   - Fix: D4 folds the producer flows into the existing producer tests rather than adding new top-level functions, or D1 lets `internal/driftengine` keep its count while its lines fall.

4. LOW, D4 against D5 in `lymnet/farmserve`: "one serve flow" conflicts with keeping several cited names.
   - D4 folds `serve_test`, `connection_test` and `update_test` into one serve flow.
   - D5 keeps cited tests such as `TestACallerOfAnotherBuildIsGrantedNoRun` (`PATTERN-lym-release`) and possibly `TestRun`.
   - The flow must be one of the kept names, or the cited tests stay beside it. Fix: D4 names the kept test the flow lives in.

5. LOW, D5's acceptance criterion against the cut of `TestRun`: the citation check may resolve to the wrong test.
   - `PATTERN-run-fsm` cites a `TestRun`, and `lymnet/farmserve` has one; the citation more likely means another package's test.
   - If the cut deletes farmserve's `TestRun`, the criterion "citation still resolves" can't tell which `TestRun` the doc meant.
   - Fix: the record states which package's `TestRun` that background names.

**Pairs checked**
- D2 rule moves against D8 file-length ratchet: held. New files stay under the cap and listed entries are lowered.
- D2 against D8 and `cmd/lym/daemonwakeups_test.go`: held. D2's bound keeps waits in the listed files.
- D2 against D5 (keeping `internal/orchengine/seam_enforcement_test.go`): held. A pure function needs no import outside the allowlist.
- D2 against the test-only-code constraint: held. Production calls each moved function.
- D2 against D4 (flows over real hubs in orchcli and beamcli): held.
- D3 rigs against D5 (deleting helpers nothing reads): held.
- D3 farmserve rig against the `PATTERN-test-isolation` constraint (farm servers start only through farmstart): held.
- D4 drift `TestDriftVerify` table against D5 keep-by-name: held.
- D4 farmserve fold against D5 cited names: broken in wording only (finding 4).
- D4 against D1 count criterion for driftengine: at risk (finding 3).
- D5 deleting re-checks against D4 serve flow covering admission: held.
- D6 guards stay against the D8 list edits: held.
- D6 self-test fold against D5 cited names: broken (finding 2).
- D6 wiring fold against `//lym:only` markers: broken (finding 1).
- D6 `tiersleep` fold against the open risk on peers' allowlist edits: held. The risk is stated.
- D7 `tier1` `--no-carry` calls against the run's limit on tmux-tier runs: held. The calls name packages and run `tier1`, not the tmux tier.
- D7 against D1 (both count tests without `TestMain`): held.
- D8 ratchet list against D2 families: held. `verify.go` is listed only if it shrinks.
- `PATTERN-network-module` constraint against D2's farmserve moves: held. The moves stay in-package.

**Tool calls**
- Read the header and allowlist of `internal/orchengine/seam_enforcement_test.go`, to see whether D2's new files would fail it; my context held only its name.
- Grepped for `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck`, to find the file and `//lym:only` marker D6's fold affects; my context held only the PATTERN text naming them.
