```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what calls, reads, asserts or documents it, and flag any member the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. New `gateslot.Tier0BaseFlag` and `Tier0BaseCall` (`internal/gateslot/tiers.go:537-546`).
   - Callers: `verifygate.go:314`, `detachfront.go:381`, `cli.go:143`, `run.go:417,420,489`.
   - Docs: `gatecli/doc.go`, `landingshed/doc.go`, `pattern/PATTERN-gate-slot.md:125-127`, `template.yaml`, `loomcli/arm.go`.
   - Tests: `detachfront_test.go`, `cli_test.go`, `verifygate_integration_test.go`.
   - Covered, with one caller left wrong: the darn tree-scoped call (finding 1).
2. New `--tier0-base` flag and `testRequest.tier0Base` (cli, run, detachfront).
   - The flag-shape refusals are documented at `doc.go:117`, the help `Long` text and the template.
   - `words()` serialization is covered by the `Tier0Base` row.
   - Covered.
3. New `computeScope` branch and `tier0BaseScope`.
   - The `computeScope` doc is updated.
   - `doc.go` "Scope" (`:126-127`) still says a call takes one of five forms and that `--base` names a base for every tier. The new path records scope form `base` on every tier, whole tier1 and tier2 included, while the package doc never says that form is shared (finding 2).
   - Readers of the scope form are `report.go:127` and `gateslot/runlog.go:736` (`TierSummaryLine`). Both are display only, so a mislabel there breaks nothing.
   - Green and whole-green records read `share.whole` through `ranWhole` and `recordPass`, not the form. Not left wrong.
4. `passedByAnotherCall` changed to a prefix test (`verifygate.go:224-229`).
   - Its one caller is `finalize.go:1320`. Its test is `TestFinalize_NarrowsTheGateToTheDiff`, whose row now holds `tier0Narrowed`.
   - The doc comment is updated. Covered.
5. `gateAndFix` and `mergeParent` set `mergeInBase` (`finalize.go:99-102, 1318-1327, 1599`).
   - `mergeParent` has three callers: `mergeAndGate` (`:1251`), the lock merge (`:474`) and `failAsCulprit` (`finalize_batch.go:227`). Only `mergeAndGate` goes on to `gateAndFix`.
   - Docs at `landingshed/doc.go:87-90`, `PATTERN-gate-slot.md`, `arm.go:389-391` and the template are updated.
   - Covered, apart from the darn tree-scoped call in finding 1.
6. PATTERN docs: `PATTERN-gate-slot.md` and `PATTERN-test-speed.md:158` are updated.
   - The `PATTERN.md` summary line for `PATTERN-gate-slot` names no narrowing form, so it needs no change.
   - The directive declares no PATTERN changes, so there is nothing to check under that bullet.
7. Commit messages: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is required.
8. Help `Long` line removed (`cli.go:96` at the base: "Each tier's stderr summary line shows its slot wait as wait…").
   - The same contract is still documented at `gateslot/runlog.go` `TierSummaryLine`, so no reader is left wrong.
   - Whether the removal is in scope belongs to the scope lens.

**Findings**

1. **LOW, design.** `internal/landingshed/verifygate.go:313-315` (with `internal/landingshed/finalize.go:1324-1326`)
   - A darn Finalize's tree-scoped call gets `--tier0-base &lt;rev&gt;` appended. In `lym gate test`, explicit targets win (`scope.go:196-197`), so the flag is silently a no-op.
   - The Info log line and `PATTERN-gate-slot.md:128-130` still claim tier0 was narrowed.
   - The verified-tree record also stores the call under a different command string from the plain targeted call.
   - Evidence: the scoped command is the key's call followed by the targets (`internal/loomcli/darnwiring.go`, `darnTreeScope` doc). `keyRunsWhole` reports true for scope `all` regardless of targets (`verifygate.go:192-206`).
   - Fix: skip `tier0Base` (and, by symmetry, `overDiff`) when the call already carries targets, or state the no-op in the pattern text.
2. **NIT, consistency.** `internal/gatecli/doc.go:126-127`, "Scope" section
   - The doc says a call takes one scope form and that `--base &lt;rev&gt;` names one base for every tier. A `--tier0-base` run also reports scope form `base`, on whole tier1 and tier2 runs as well.
   - The package doc never says that `scope_form: base` also labels this mixed run.
   - Evidence: `scope.go:551` returns `scope{form: scopeBase, ...}`; `tiers.go:165` sets every run's `scopeForm` to `sc.form`.

**Tool calls**

1. Grep of the repo for docs and code describing `DiffCall` and `--diff` narrowing, to find affected-set members the manifest lacked.
2. Grep of docs, pattern, specs and stencils for `--diff`, to find docs and specs outside the manifest.
3. Read of the `RunRecord` fields and a grep of `doc.go` for the scope-form wording and the help size cap, to check the scope-form docs.
4. Read of `doc.go`'s Scope and Scoper sections, and a check of where the removed help line's content survives.
