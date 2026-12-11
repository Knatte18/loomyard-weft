```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, what it reaches, and whether that is covered**

1. **`applyReinterpretations` gained a `firstWrite bool` parameter** (`internal/hubreconcile/reinterpret.go:56`).
   - Callers are `walk.go:304` and `reinterpret_test.go:84`. Both are updated, so this is covered.
   - Nothing exports it through `export_test.go`, and nothing outside the package calls it.
2. **New `holdsNoModuleConfig`** (`reinterpret.go:98`).
   - Its only caller is `walk.go:287`. Covered.
3. **New behaviour: a board with no module config file gets every marker and no Rewrite.** These are the places that describe or depend on it:
   - Package doc `internal/hubreconcile/doc.go:82-83`: updated. But the phrase "as a new hub's" contradicts the clone path. `CloneAndWire` (`clone.go:73`) runs `ReconcileHubWideAt` with `Apply: true` before `Ensure`. For each absent hub-wide file, `decideHubBaseFile` (`hubbase.go`, `changed := !in.present` → `SparseBaseHeader`) writes a header-only file. So a new hub's board does hold module config files when the walk runs. See finding 2.
   - The `reconcileHubWide` and `applyReinterpretations` doc comments are updated, and they match the code's condition.
   - `pattern/PATTERN-config-layers.md:209-210`: updated. The `PATTERN.md:22` one-liner says nothing about first writes, so it needs no change. `pattern/PATTERN-heddle-instructions.md:35` mentions a reinterpretation but not this case, so it is unaffected.
   - Tests: the new `TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing` covers the board state with no config directory. No existing test expects a flag line on a board with no config directory. Covered for that state, but not for the state the clone produces. The handler or the correctness lens covers that.
   - The source study `docs/research/typescript-hub-trial.md` and its index entry `docs/research/README.md:277-278` are **not updated**. See finding 1.
   - Stencils: none mention the reinterpretation first-write case. No `Pattern-Departure:` trailer is in the range, and nothing is declared under PATTERN changes, so no declared entry is missing.

**Findings**

1. **BLOCKING · design · `docs/research/typescript-hub-trial.md:3-10` and `docs/research/README.md:278`**
   - The change acts on the study's `fresh-hub-reconcile-notice` gap, but the study's preamble and its index entry still say "open; nothing has yet acted on the study."
   - `PATTERN-research-preamble` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
   - Evidence:
     - `pattern/PATTERN-research-preamble.md` Rule, last bullet.
     - The gap note at `typescript-hub-trial.md:83-84`.
     - The board entry, which cites `docs/research/typescript-hub-trial.md` (decision record Goal).
     - `git log` over the range: one commit, 6966eed, which touches neither file.
   - Fix: update the preamble's `outcome`, and its `status` as fits, plus the index entry's outcome line, naming this gap as acted on.
2. **MEDIUM · consistency · `internal/hubreconcile/doc.go:82` and `pattern/PATTERN-config-layers.md:209`**
   - The doc's "as a new hub's" and the pattern text both say a new hub reaches the walk with no module config on its board. `lym fabric clone` writes and commits every hub-wide module's base file before `hubreconcile.Ensure` runs.
   - Evidence:
     - `clone.go:73`, `ReconcileHubWideAt(..., HubWideOptions{Apply: true})`.
     - `configsync.go:530-538`, which writes `outcome.file`.
     - `hubbase.go`, `decideHubBaseFile`: `changed := !in.present`, and an absent non-seed-only file gets `SparseBaseHeader`.
   - So the documented first-write case is not the case a new clone produces. The underlying code defect is the handler's or the correctness lens's to raise; this finding covers only the docs.

Tool calls:
1. grep for callers of `applyReinterpretations` and `holdsNoModuleConfig` and for docs naming reinterpretation markers: the manifest had no repo-wide search.
2. Read the `PATTERN-heddle-instructions` mention and the source study's preamble and index references: the manifest did not include the study the board entry cites.
3. Read `pattern/PATTERN-research-preamble.md` and the study's clone lines: needed to apply the preamble rule to this change.
4. Read the study's gap note (lines 78-90) and its index entry in `docs/research/README.md`: needed to confirm the outcome text was not updated.

I created no throwaway repositories.
