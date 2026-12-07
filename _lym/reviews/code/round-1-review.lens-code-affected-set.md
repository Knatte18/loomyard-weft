```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I checked everything that calls, reads or asserts it.

**Affected set per change**

- **New key `language.rename_checks`** (`config.go`, `template.yaml`, `doc.go`). Covered:
  - `config_test.go`
  - `webstercli/wiring_test.go`
  - `docs/overview.md:382`
  - `docs/python-hub.md`
  - `loom-plan-spec.md:253`
  - an older binary reading the key only gets a warning (`configengine/config.go:263`, `warnUnknownKeys`)

  Not covered:
  - the `ConfigTemplate` doc comment (`internal/languageconfig/template.go:12-13`) still describes the template as only the skills and rename_tools lists.
  - `websterengine/keynames.go` spells the key name as literals instead of using languageconfig's named constants. This is finding 1.
- **New `CheckRenameTools` / `RunRenameCheck` / `ErrRenameToolUnrunnable`.** Covered:
  - its callers: `renametooling.go`, `loomcli/wiring.go:904`
  - the `verifyrun.Run` allowlist (`cmd/lym/verifiedtree_test.go`)
  - the `PATTERN-gate-slot.md` background bullet
  - the `verifyrun` package doc
  - `languageconfig/doc.go`
- **`ErrRenameToolMissing` moved to `renametooling.go` with new text; `renameToolRefusal` now takes a `RenameTooling`.** Covered:
  - `webstercli/beginbatch.go:205` and `webstercli/recoverbatch.go:320` still emit `rename_tool_missing`
  - `TestRenameToolMissingEnvelope` (`verbs_test.go:1260`) still asserts the envelope and `lym webster &lt;verb&gt; 1`
  - the Master stencil, `webster-template-master.md:186`, is updated
  - `loom-block-plan-cards.md:8` and `loom-plan-checks-spec.md:146` describe the plan-gate check, which is unchanged and still correct
- **`BeginDeps` / `RecoverDeps` / `websterCLI` / Weaver `RunDeps` field `RenameTools` → `Rename RenameTooling`.** Covered:
  - every reader: the `render.go` call sites and the `weaverengine/run.go` render input
  - the wiring tests' `//lym:seam` lines (battencli, loomcli ×3, envkit ×3)
  - envkit `nilLegal` `WeaverDeps.Rename.Run`
  - the weaver and webster tests
  - `weaverengine` importing `websterengine` is not new: the base commit already imports it, e.g. in `verify.go` and `record.go`
  - `loomshed/plancontext.go` and `loomcli/validate.go` keep their own `RenameTools` for the plan gate, which this diff does not change
- **Weaver runs the check at the start of each batch.** Covered:
  - `weaverengine/run_test.go`
  - `docs/python-hub.md`
  - the Weaver batch stencil only renders `{{.rename_tools}}`, so it needs no change
- **Python rename rule (docs).** Covered: `docs/python-hub.md` and `languageconfig/doc.go`. No other repo file names rope as a word (grep -w).
- **Commit messages.** The `Root-Cause:` trailer on `5b40c0f` names the defect the diff removes, in `renameToolRefusal`. No `Pattern-Departure:` or `Loosened-Check:` trailer is needed or present.
- **Declared PATTERN changes.** None were declared in the directive, so there is nothing to check.

**Findings**

1. **BLOCKING · design** · `internal/websterengine/keynames.go:25-28`. `renameChecksKeyName` hard-codes `"language"` and `"rename_checks"` as literals. Both are already named constants in `languageconfig` (`moduleName`, `renameChecksKey`, `config.go:25`).
   - This breaks `PATTERN-code-conventions` ("one named constant, declared once and referenced everywhere, never a repeated literal", `pattern/PATTERN-code-conventions.md:11`).
   - It also breaks `PATTERN-config-key-names` ("rendered in Go by `configengine`'s one key-name helper from named constants").
   - The older `renameToolsKeyName` repeats the same literals, but that code predates this diff.
   - `websterengine` already imports `languageconfig` (`renametooling.go`), so the fix is to export the key name from `languageconfig` and use it here.
2. **LOW · consistency** · `internal/languageconfig/template.go:12-13`. The `ConfigTemplate` doc comment says the template holds "an empty language.skills list and an empty language.rename_tools list". The diff added `rename_checks: []` to `template.yaml:3`, so the comment no longer matches the file.

Tool calls:
1. Grepped docs, PATTERN, contracts and internal for language-key, Executable-key and `rename_tool_missing` mentions. The manifest had not searched docs or the orch role for these.
2. Grepped `docs/overview.md` and `orch-role.md` for Executable-key and rename mentions, and read the Named-constants rule in `PATTERN-code-conventions.md`, which the manifest had not read.
3. Read the `template.go` and `config.go` Load doc comments, `doc.go:14-24`, and the base commit's `weaverengine` imports of `websterengine`. None of these were in context.

No throwaway repositories were created.
