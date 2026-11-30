```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked who calls, reads or asserts each change in commit 70b2426d6, plus the declared PATTERN changes and the commit message.

**What each change affects, and whether it is covered:**
- **`cmd/lym/main.go`, root `Long`:** No test, doc or fixture quotes the old "Loomyard task tracker" sentence (grep over docs, internal and cmd). The boardcli `task-tracker board` strings describe the board, not `lym`. Covered.
- **`internal/loomcli/cli.go`, `run` `Long`:** No test or doc mirrors the "tmux-free" or row-list text. Webster is a real recipe row (`loomrecipe/recipe_test.go:354`). Covered.
- **`roundgate.go` header:** Callers are `wiring.go:965` (the verify gate), `landingdeps.go:892` (the landing producers) and `darnwiring.go:45,90,238`. The new text matches them. Covered.
- **`wiring.go:660`, "the landing rows read the hub's file":** Covered.
- **`wiring.go:1295`, "NewFinalize opens its fabric pair eagerly at construction":** Not covered. `landingshed.NewParentAlign` (`internal/landingshed/parentalign.go:82`) also calls `newResolver`, which calls `deps.OpenFabric()` at construction (`internal/landingshed/deps.go:35`). The comment's reason, keeping that open out of `wire()`, applies to NewParentAlign too.
- **`shedrecipe/recipe.go`, `Env.Landing`:** Its consumers are `landingRowDeps` (`entries_simple.go:47`), which feeds `parentAlignEntry`, `finalizeEntry` and `prReviewEntry`. "Each row's entry hands a copy to its landingshed constructor" matches them. Covered.
- **Other `Publish` comments in the same two packages, the board entry's fourth item:** Not covered. Four comments still describe a `Publish` row or `NewPublish` as existing (findings 2 and 3).
- **`docs/overview.md`, provider-invariant bullet:** The rest of the execution-stack section still calls the llm driver "a Claude strand" (`docs/overview.md:2075`). The driver resolves its engine through `loomengine.ResolveDriver` with a modelspec registry (`internal/loomengine/driver.go:38`). The handler owns this; noted only.
- **PATTERN:** No declared PATTERN changes, so there is nothing to land. The commit message carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.

**Findings:**

1. **MEDIUM · design · `internal/loomcli/wiring.go:1295`.** The comment names only NewFinalize as opening its fabric pair eagerly, but NewParentAlign does too. The summary's "which only it does" is false.
   - Evidence: `internal/landingshed/parentalign.go:105` calls `newResolver`; `internal/landingshed/deps.go:35` runs `fabricHandle, err := deps.OpenFabric()`.
   - Fix: name both, e.g. "NewParentAlign and NewFinalize open their fabric pair eagerly at construction." Drop "which only it does" from `_lym/landing/summary.md`.

2. **MEDIUM · scope · `internal/loomcli/rownotice_test.go:189` and `internal/loomcli/wiring_test.go:601`.** Both comments still say "the Publish and Finalize rows refuse to build without them". This is the board entry's fourth item, left undone in loomcli.
   - Evidence: the grep results at those two lines.
   - Fix: write "the landing rows refuse to build without them".

3. **MEDIUM · scope · `internal/shedrecipe/entries_simple_test.go:27` and `:169`.** The comments still name `NewPublish/NewFinalize` and "Publish and Finalize override it". Same board item, left undone in shedrecipe.
   - Evidence: line 27 reads "which legally satisfies NewPublish/NewFinalize"; line 169 reads "Publish and Finalize override it".
   - Fix: replace the `NewPublish`/`Publish` mentions with `NewParentAlign`/`NewFinalize`, or with "the landing constructors" and "the landing rows".

4. **LOW · consistency · `internal/webstercli/verify.go:34`, `internal/loomshed/webster.go:125`, `internal/loomrecipe/shape_test.go:2`, `internal/loomrecipe/fixture_test.go:480`.** These still name the removed `Publish` row. The `webstercli` one is operator-facing `lym webster verify --help` text. They sit outside the two packages the board entry names, so this is a leftover of the same staleness, not unmet scope.
   - Evidence: `verify.go:34` reads "Webster-Burler-Fix's verify gate and Publish and Finalize call".
   - Fix: either leave them, or replace `Publish` with the landing rows. They are out of the board entry's scope, so fixing them is a call for the parent.

Not findings: `Publish` used as an arbitrary row name in test data (`reviewstatus_test.go`, `checklist_test.go`, `looplock_test.go`, `landingdeps_test.go:430-454`), and `docs/benchmarks/test-redundancy.md:1321`, a dated measurement report.

Tool calls:
1. grep for `NewPublish`, `Publish` row phrases and the old overview and help wording across internal, cmd, docs and PATTERN. The manifest covered only loomcli and shedrecipe.
2. grep for mirrors of the changed help text, plus a read of `webstercli/verify.go:28-38`. These are outside the manifest; I needed them to find who reads the changed strings.
