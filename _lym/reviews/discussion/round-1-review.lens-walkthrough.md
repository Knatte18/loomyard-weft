```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism on one concrete case.

**Walkthrough list**
- D1, `planglyph` cut on its own (eight `tier1` tests, 1211 git calls): purpose met. This holds as long as D2 and D4 hold for `planglyph`.
- D2 `planglyph`, a `Delta` call where git is killed (`exit -1`) and quarry still answers: purpose met for `Delta`. It is **not met for `EncloseAt`**, which runs the same precedence inline and is outside the pure function.
- D2 `burlerengine`, a review whose seats run returns an `ErrNotStarted` error (today's `TestEngine_Review_Outcomes` row): purpose **not met**. The function's stated inputs leave out the run error that the mapping branches on first.
- D2 `loomcli`, the stencil-pin candidate (`TestSeedAndCommitBootstrap_PinsStencilsOnTheFirstSeedOnly`): the purpose is open, because whether this is a decision is left to Plan. The handler owns that question; my walkthrough meets it again under D4 below.
- D3 `planglyph` rig, `newGlyphChainRepo` plus `newDeltaFixtureRepo`: purpose met. Both build on `deltaFixtureRepo`.
- D4 `loomcli`, folding `stencilpins` and `notifystamp`: purpose **not met for `stencilpins`**, which has no family to fold into. `notifystamp` folds, but the family it joins loses `t.Parallel`.
- D4 `planglyph`, the eight tests becoming two: purpose met for the leg list. `TestGlyphChain_Delta` builds one repository per shape row, and one repository of a few commits must replay every Create/Rename/Delete leg of each row in sequence. That is feasible, so this is not a finding.
- D5 kept tests: purpose met. `TestParentAsks_KeptCopiesAcrossProcesses` exists, and the four `tier3` smoke tests (smoke_assist 1, smoke_cluster 2, smoke_round 1) match.
- D6, the "before" figures from a whole-package `tier1` call on the merge-base tree: purpose **not met when the call is carried**, since a carried call measures nothing.
- D8, the `tiersleep` allowlist entry for `validateprogress_test.go`: purpose met.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D2, `internal/burlerengine` bullet
   - Summary: the pure function's stated inputs (the shuttle's classified outcome and the gate's answer) leave out the run error that `concludeReview` and `concludeFix` branch on first.
   - The run-error branches are `ErrSeatNotStopped`, `ErrNotStarted` without `ErrSetupScreen`, and `ErrRequirementsUnmet` under a fix fan.
   - So today's `Outcomes` table rows, which feed `shuttleengine.ErrNotStarted`, have no place in the function as specified. Feeding them in would mean building another module's error values, which D2's rule ("a row builds the package's own facts, never another module's output") forbids.
   - Fix: name the run-error classification as booleans in the package's own fact struct, which the caller derives with `errors.Is`.
   - Evidence: `internal/burlerengine/review.go:275-288`, `internal/burlerengine/fix.go:350-366`, `internal/burlerengine/review_test.go:202-207`, `internal/burlerengine/fix_test.go:256-261`.

2. MEDIUM · design · `_lym/discussion/decision-record.md` D4, `internal/loomcli` `tier1` bullet
   - Summary: `stencilpins` is listed as a single-case flow that "folds into the family whose hub shape it shares, or goes where D2 moved its rule", but it has no hub shape.
   - It runs on a bare temp dir with `FABRIC_SKIP_GIT=1` and a `git init`'d records directory, and it enters through the unexported `c.seedAndCommitBootstrap`.
   - If D2's bound finds the pin rule is no decision, the bound's fallback ("its tests only fold") has no family to fold into, so the walk ends with no defined outcome. Today's entry point is also below the surfaces `PATTERN-loom-core` admits.
   - Fix: decide its outcome now, either as a `loomcore` row or as a step of a named family entered through a cobra verb or wiring member.
   - Evidence: `internal/loomcli/stencilpins_integration_test.go:27-47`, `pattern/PATTERN-loom-core.md:22-25`.

3. MEDIUM · design · `_lym/discussion/decision-record.md` D6, and its `Review: D6` criterion
   - Summary: the "before" call runs on an unchanged tree, and `lym gate test` carries a tier "where its last green run covers the unchanged tree". A carried call starts no test binary, so no `package_costs` entry's `measured` time matches it.
   - D6 names no `--no-carry` and no fallback, so the step that should produce the "before" cost figures can produce none. Its matching rule also has no way to tell a carried call from a missing figure.
   - Fix: prescribe `--no-carry` on both calls. As proof the call reached the tests, name a nonzero `processes` count in the matched entry.
   - Evidence: `lym gate test --help` line 41 (`--no-carry`); `lym gate report` output, whose `latest.measured` and `host` fields I read.

4. LOW · design · `_lym/discussion/decision-record.md` D2, `internal/planglyph` bullet
   - Summary: the pure function covers "the classification of a `git` run and of `Delta`'s answer", but `EncloseAt` applies the same precedence inline and keeps it.
   - That precedence is: a captured git failure outranks quarry, a quarry error is wrapped in `ErrQuarryUnavailable`, plus a length check.
   - After the move, `EncloseAt`'s copy is still reached only through real git, in the hostile-git test's EncloseAt row. The decision's purpose of no I/O-only rule is missed for one of the function's two callers.
   - Fix: name `EncloseAt` as a caller of the same function, and its length check as a fact.
   - Evidence: `internal/planglyph/repo.go:195-213`, `internal/planglyph/delta.go:31-48`, `internal/planglyph/delta_integration_test.go:111` (the "EncloseAt, git gone" row).

5. LOW · design · `_lym/discussion/decision-record.md` D4, `internal/loomcli` `tier1` bullet (`notifystamp`)
   - Summary: `TestNoticeSeams_StampTheNoticesTheyPost` is serial because it sets the strand environment variable (process-global), and its last step sets `FABRIC_SKIP_GIT`/`FABRIC_SKIP_PUSH`.
   - Folding it into a pair-hub family carries that serial constraint into the family, whose other steps then lose `t.Parallel`.
   - D4 states no handling, and its bound ("no flow raises a package's cost baseline") does not cover the lost parallelism.
   - Evidence: `internal/loomcli/notifystamp_integration_test.go:138-142` and `:217-218`.

Throwaway repositories created: none.

Tool calls:
1. Read `internal/planglyph/repo.go:170-215` and `glyphchain_integration_test.go:20-92`: needed to see `EncloseAt`'s precedence and the glyphchain rig's repository shape.
2. Grepped the hub registrations of the single-case `loomcli` flows and the `TestParentAsks` names: needed to see which family each flow could fold into, and to confirm the kept burler test exists.
3. Read the heads of the `resumerefusal`, `brokerrun` and `smoke_prebootstrap` tests: needed to see the fixtures they build, which the manifest did not show.
4. Grepped the `burlerengine` `Outcomes` tests: needed to see whether today's rows feed `shuttleengine` sentinel errors, to walk D2's burler case.
