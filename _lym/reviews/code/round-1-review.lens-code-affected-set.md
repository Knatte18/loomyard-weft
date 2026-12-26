```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, covering what the diff's four corrected claims force outside the lines it touches.

**Affected set, per change**

1. **Verify-fixer exception** (`contracts/specs/loom-plan-spec.md:359-360`)
   - `docs/overview.md:1113-1114` already says a failure no source edit can fix stops the row with no fixer. Covered, and it agrees.
   - `contracts/specs/llm-model-spec.md:140` states only which rung a verify fixer runs on. Not affected.
   - `contracts/specs/implementer-spec.md`, outcome table: "Stuck: any other fault, its reason naming the way forward" covers the new halt. It agrees.
   - `contracts/stencils/weaver/weaver-body-verify-fix.md` is the body given to a fixer that was started. Its search hit does not say when one starts.
   - `pattern/PATTERN-gate-slot.md`, section Gate fixer: "a runner crash gets none" does not conflict.
   - Tests: the filename search showed `specs_test.go:58` and `stencilstore_test.go:198`, which list this spec by name and path. It showed no assertion on the changed sentence.
   - Result: covered.

2. **Dossier in a run's records** (`docs/hub-view.md:292-293`)
   - The code is `internal/viewcli/records.go:48` and `:86`, and the text matches its order.
   - `README.md:210` lists "the decision record, the plan's cards, each review round and the change description". I saw only that line, and nothing in it presents it as the hub view's record list, so I raise nothing.
   - `docs/overview.md:2233-2234` describes the dossier file and agrees.
   - `pattern/PATTERN-hub-view.md` lists no records.
   - Result: covered.

3. **What starts the hub config reconcile** (`docs/overview.md:409`, `docs/shared-libs/configengine.md:172-174`)
   - `docs/overview.md:409` and `configengine.md:173-174` both name the autonomy-cell write. The sentence just above in `configengine.md` is not aligned, see finding 1.
   - `docs/overview.md:2934` says the reconcile rewrites a stored `halts` or `full`. It agrees.
   - `internal/configcli/doc.go:68-70` states the cell-write reconcile. It agrees.
   - `internal/configcli/configcli.go:772-776`, the `lym config reconcile` help, lists the reconciles that keep an unknown key. It names neither the cell write nor motif. This is Go help text, outside the goal's scope (`README.md`, `docs/`, `contracts/specs/`), so it is not a finding against this diff. It could be a board note.
   - `pattern/PATTERN-config-layers.md:10` ("Only `hubreconcile.Ensure` reconciles…") still holds.
   - No stencil hit describes the trigger, and the one heddle hit (`internal/heddleengine/doc.go:65`) is about rendering.
   - Result: covered in scope, except finding 1.

4. **Rubric items**
   - Stencil wording: the diff changes no stencil.
   - Declared PATTERN changes: none declared, and none in the diff.
   - Commit messages and departures: one commit, `0c18c9f80`, with no trailers. I see no departure that needs one.

**Findings**

1. **LOW, consistency, `docs/shared-libs/configengine.md:172`**
   - Summary: the sentence the diff extends still names only "the loom or arras config", while the matching list in `docs/overview.md:409`, which the diff also edited, says "the loom, arras or motif config". The two corrected texts therefore disagree on the same trigger.
   - Evidence: `docs/shared-libs/configengine.md:172`, `docs/overview.md:409`. Motif is a config module of its own (`internal/loomengine/keys.go:50`), loaded at `internal/loomengine/config.go:924`. `internal/loomcli/cli.go:261` reconciles before most loom verbs.
   - Caveat: the omission was there before this diff, and I did not check whether the motif part changed since `c2fcc0054`.
   - Fix: write "the loom, arras or motif config" in `configengine.md:172`.

Outside my lens: `docs/overview.md:323` still says "or at full hands each line", which uses the old autonomy level name.

**Tool calls**

1. Searched the repository for the corrected wordings. My context held only the hits in docs and specs, not those in Go, tests or `pattern/`.
2. Searched for tests that name the changed docs and for other lists of a run's records. My context had no test readers.
3. Read `hubreconcile/reinterpret.go`, the motif config call sites and `configengine.md:30-60`, and ran a history search on the motif wording. My context did not show motif's loading.
4. Read the `lym config reconcile` help and searched stencils, heddle and `pattern/` for the reconcile trigger. Call 1 had pointed to the help text.
5. Searched stencils, specs and `pattern/` for the verify fixer, and read the outcome table in `implementer-spec.md`. My earlier fixer search left out stencils and `pattern/`.

I created no throwaway repository.
