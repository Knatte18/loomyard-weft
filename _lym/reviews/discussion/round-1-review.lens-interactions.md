```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens of this round's review of the discussion record pair. I checked each pair of decisions acting on the same state and each acceptance criterion against the decisions it touches.

**Pairs checked**

- D2 planglyph classification × D4 planglyph hostile-git test: held. The tier0 rows hold the precedence, and the hostile-git test keeps one exec per stand-in shape, `EncloseAt` included.
- D2 planglyph (Delta only) × `EncloseAt`'s same `git.failure` precedence: partly held. See finding 3.
- D2 loomcli moves × D4 `builderCallCap` count: held. A move removes call sites, and the cap is counted after the last parent merge.
- D2 Bound ("tests only fold") × D4 loomcli single-case fold rule × D4 exported-surface criterion: broken for the stencil-pins flow. See finding 1.
- D2 burlerengine mapping × D5 deletion of the shuttle's own classification: broken at the run-error branches. See finding 2.
- D2 rule kept in loomcore with its words × D5 wording-pin deletion × D2 criterion that the loomcli assertion is gone: held.
- D2 new production file and ratchet × Constraint `PATTERN-file-length` × Review D2: held.
- D2 new loomcore rows × D1 fewer-lines criterion: held. `loomcore` is not one of the six packages.
- D3 planglyph rig on `testdata/glyphchain` × D5 subdirectory deletion "once no leg reads it": held.
- D3 burlerengine `TestMain` branch × D4 kept `tier1` cross-process test: held.
- D3 burlerengine `fakeShuttle` × D2 pure function over its own facts: held.
- D4 loomrecipe shed flows × D5 deletion of shedengine routing mechanics: held. The two were reconciled at Turn 4.
- D4 planglyph legs × D4 criterion "drive only exported calls": held. The glyphchain tests enter through `ValidateDispatch` and `ValidateFormat`.
- D4 hostile-git test (serial, replaces PATH) holding the planted fsmonitor case × the `t.Parallel` constraint: held. The test touches process-global state.
- D4 cost bound × folding single-case flows into families × D4 git-call criterion: held at package level.
- D5 export-for-test deletion × D5 keeping exports that other packages call × Constraint `PATTERN-test-only-code`: held.
- D6 costs before ("before its first change to the six") × D2 loomcore edits × Notes: held.
- D6 costs after × D4 cap after the last parent merge × Open risk on `git-reads-in-process`: held. D6 names a landing merged in between.
- D8 × D5 removal of `validateprogress_test.go` × the `tiersleep_test.go` allowlist: held.
- D1 fewer top-level tests × D5 guard self-tests folding into one table per guard: held.

**Findings**

1. MEDIUM, design. Location: `_lym/discussion/decision-record.md`, D2 Bound and D4's `internal/loomcli` `tier1` bullet. A loomcli candidate kept by D2's bound only "folds", but D4 offers it no home, and keeping it breaks the D4 criterion.
   - D4 folds a single-case flow only into a family whose hub shape it shares, or moves it with its rule under D2.
   - The `stencilpins` flow uses no registered hub. It builds a temp dir with `git init` under `FABRIC_SKIP_GIT`, and it enters through the unexported `c.seedAndCommitBootstrap`, not a verb or a wiring member.
   - If the plan judges the first-seed-only pin candidate a no-move under the bound, the flow has nowhere to fold. Keeping it as it is fails the D4 criterion that flows "drive only exported calls, `lym loom` verbs or the surfaces `PATTERN-loom-core` lists".
   - Evidence: `internal/loomcli/stencilpins_integration_test.go:27-56`, and `pattern/PATTERN-loom-core.md:22-25`.
2. MEDIUM, design. Location: `_lym/discussion/decision-record.md`, D2's burlerengine bullet × D5's third deletion class. D2's fact set (the shuttle's classified outcome and the gate's answer) leaves out decisions burler makes over the run error, which D5's deletion can sweep away.
   - The omitted decisions are: `ErrSeatNotStopped` becomes `ErrHalfNotStopped`; `ErrNotStarted` without `ErrSetupScreen` becomes a NotStarted `OutcomeDied` result with a nil error; `ErrRequirementsUnmet` under a fix fan becomes the twill engine refusal; and the fix fan's fork audit.
   - D5 deletes tests of "the shuttle's own classification of a session". That class can take the tests of these burler-owned branches, and no D2 row holds them, so a rule goes untested. The Done-when says no rule may be left untested.
   - Evidence: `internal/burlerengine/review.go:275-289` and `internal/burlerengine/fix.go:350-363,374-383`.
3. LOW, consistency. Location: `_lym/discussion/decision-record.md`, D2's planglyph bullet and its acceptance-criterion row. The pure function is defined over "`Delta`'s answer" alone, but `EncloseAt` applies the same captured-failure precedence.
   - The record does not say whether `EncloseAt` calls the new function. If it does not, the precedence lives twice, and only the hostile-git test's "EncloseAt, git gone" row holds the second copy.
   - Evidence: `internal/planglyph/repo.go:205-206` and `internal/planglyph/delta.go:40-46`.

**Tool calls**

- Read the calls the glyphchain tests make at `internal/planglyph/glyphchain_integration_test.go:92-330`, to check whether the D4 legs enter only through exported calls. The context did not show those test bodies.
- Read the setup of `internal/loomcli/brokerrun_integration_test.go` (lines 53-110), to check whether that flow shares a family's hub shape. The context did not show it, and the result was inconclusive.

I created no throwaway repository.
