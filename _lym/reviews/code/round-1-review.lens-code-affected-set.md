```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, find what reads or describes it and check whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered**

1. **`withTimeoutMin` / `elapsedSinceNow` now take a monotonic-only signature.**
   - Callers: `build.go:43`, `copies.go:66` and `tierrun.go:140` all pass `elapsedSinceNow()`, so they compile and change behaviour together. Covered.
   - Tests: `tierrun_test.go` is the only one. Covered.
   - Docs: `doc.go:383-390` is updated. The `runlog.go:27` timeout line wording is unaffected. A search for "wall-clock", "whichever has run further" and "slept through" outside gatecli finds no other doc of this bound. `template.yaml` does not describe how the bound counts. Covered.
2. **`isMarkedCall` keeps scope `marked` beside explicit targets.**
   - Readers: `only.go:49` (a listing failure now refuses a narrowed marked call too), `scope.go:190`, `withGateScope` (returns early on targets, so cards stay untouched; `flagShapeRefusal` already refuses targets beside `--card`), `scopeInvocations` (`tiers.go:291` gives the marked form no invocations), the `tiers.go:190` refusal (only for `scopeTargets`), the `acquireSlot` site label and the detachfront words. Covered.
   - Docs: `doc.go:40` and the Held tests section, `cli.go:77`, and the comments in `scope.go`. Covered.
   - Not covered: `doc.go:121` and `doc.go:124` (see F2).
3. **`markedInTargets` / `targetNamesDir` and the new refusal.**
   - Docs: `doc.go:291-296` and the summary. Covered.
   - Tests: the `scopes_integration_test.go` rows. Covered.
   - Stencil: the darn fragment points at the same way forward, but its spelling differs (see F3).
4. **`--copies` refused beside a marked key.**
   - `gateKeyRefusal`, `doc.go:297`, the `copies_test.go` row. Covered.
   - `doc.go:44-45` (copies need `--gate` and targets) does not state the marked exception, but the Held tests paragraph does. Covered.
5. **New step in the darn stencil.**
   - The shell guard steer (`shellguard/rows.go:783,828`) itself tells agents to use `--tier`, so no guard row contradicts the new call. `flagShapeRefusal` accepts `--tier` with a package and no `--gate`, and `namesPackage` holds for the tmux tier.
   - Not covered: the fragment is runner-neutral, and the new line is Go-only (see F1).
6. **`PATTERN-test-speed.md`, `//lym:only` section, lines 160-165.** It describes the marked scope without the narrowing, but nothing it says is now false. No PATTERN changes are declared for this round. Covered.
7. **Commit messages.** Both fix commits carry a `Root-Cause:` naming the defect their diff removes: `withTimeoutMin`'s max of the two clocks, and `isMarkedCall` dropping the marked scope beside targets. No `Pattern-Departure:` trailers. Covered.

**Findings**

- **F1 — MEDIUM, consistency, `contracts/stencils/darn/darn-fragment-make-change-gated.md:35`.**
  - The added way forward hard-codes Go's `-- -run '^&lt;its name&gt;$'` filter in a fragment that is otherwise runner-neutral.
  - The fragment speaks of "one package or project" and "the args by which the tier's runner selects one class" (lines 30-32), and its later steps handle .NET (`IsTestProject`, `-p:&lt;property&gt;=true`).
  - "A tier the key does not run" applies to a dotnet hub too, and there `-run` selects nothing. That breaks PATTERN-code-conventions: "no language … is hard-coded".
  - Fix: name the filter the tier's runner takes, as line 31 already does.
- **F2 — LOW, consistency, `internal/gatecli/doc.go:121` and `:124`.**
  - The scope-form paragraph still says "Explicit targets replace each run's `{targets}` verbatim and run in the `-C` directory, else in the tier's `dir`", and "Explicit targets that no listed tier's command takes are refused before any slot".
  - A key of scope `marked` now does neither. Its targets only filter which marked packages the guard step runs, and listed tiers never take them.
  - Line 40 states the exception, but these two sentences, read alone, are now wrong for a marked call.
- **F3 — LOW, consistency, `internal/gatecli/only.go:118` vs `contracts/stencils/darn/darn-fragment-make-change-gated.md:35` (and `doc.go:296`).**
  - The refusal and the package doc name the way forward as `-- -run &lt;its name&gt;`, while the stencil names `-- -run '^&lt;its name&gt;$'`.
  - The unanchored form also runs every test whose name contains `&lt;its name&gt;`, so the two texts promise different runs for the same purpose.

Tool calls:
1. Grepped repo docs and tests for the old "replace the key's scope" and wall-clock wording, the `TierTimeoutLine` definition, and other tests of `withTimeoutMin`: my context did not yet show where else these are stated.
2. Grepped gateslot, contracts and pattern for `timeout_min` and explicit-targets descriptions: to find rule docs and the template text describing the changed behaviour.
3. Grepped `doc.go` for statements about targets, and found the upkeep call and stencil callers of `--gate`: my context held only the diff hunks of `doc.go`.
4. Read `doc.go` lines 262-300 and grepped the `--gate` call sites in specs and stencils: to check the Held tests section against the new code.
5. Grepped `internal/shellguard` for `--tier` rows and read the darn fragment's lines 20-40: to check the new stencil call against the guard and the fragment's surrounding wording.
