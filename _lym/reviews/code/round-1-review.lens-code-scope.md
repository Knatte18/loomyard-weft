```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (code-scope lens).

**Decisions** (the decision record has no `Added after Discussion` entries)
- D1: Have the Python rename instruction name the `uv run --no-project --with rope python` invocation.
- D2: Have lym check that the configured rename tool is runnable and report it before the card starts.

**Per change**
- C1, the `language.rename_checks` key: `internal/languageconfig/config.go`, `template.yaml`, the key section of `doc.go` and `config_test.go`. Traces to D2.
- C2, `CheckRenameTools`, `RunRenameCheck` and `ErrRenameToolUnrunnable`: `internal/languageconfig/renamecheck.go` and its two tests. Traces to D2.
- C3, the `verifyrun` direct-caller allowlist: `cmd/lym/verifiedtree_test.go`, `pattern/PATTERN-gate-slot.md` and the `internal/verifyrun/run.go` package doc. Forced by C2, which adds a direct caller of `verifyrun.Run`.
- C4, the batch-start check:
  - `RenameTooling`, `CheckRenameTooling` and the moved `renameToolRefusal`/`ErrRenameToolMissing` in `internal/websterengine/renametooling.go`;
  - `beginbatch.go`, `recoverbatch.go` and `keynames.go`;
  - `internal/webstercli` (`cli.go`, `wiring.go`, `beginbatch.go`, `recoverbatch.go`);
  - `internal/loomcli/wiring.go`;
  - `internal/weaverengine` (`run.go`, `verify.go`);
  - the engine, wiring and Weaver tests.

  Traces to D2.
- C5, the seam markers in the wiring and envkit tests and the `WeaverDeps.Rename.Run` nil-legal entry in `envkit.go`. Forced by C4's new `RenameTooling` type.
- C6, the `webster-template-master.md` refusal line and the `loom-plan-spec.md` paragraph. Forced by C4, which widens what `rename_tool_missing` means.
- C7, the Python rename rule and check example in `docs/python-hub.md` and the Python paragraph of `internal/languageconfig/doc.go`. Traces to D1; the check example also serves D2.
- C8, the `internal/languageconfig/` row in `docs/overview.md`. Forced by C1.

**Per decision**
- D1 is built by C7. lym ships no Python rule (the template lists are empty under `PATTERN-code-conventions`), so the documented rule is the only instruction the repository owns.
- D2 is built by C1, C2 and C4, with C3, C5 and C6 forced. It is built only partly; see the finding below.

No change traces to no decision, and no commit carries a `Pattern-Departure:` trailer.

**Findings**

1. MEDIUM, class `scope`.
   - Location: `internal/websterengine/renametooling.go:41-50`, with the template default at `internal/languageconfig/template.yaml:3`.
   - Summary: D2 asks lym to check that the configured rename tool is runnable and report it before the card starts.
     When `language.rename_tools` lists a rule but `language.rename_checks` is empty, `CheckRenameTooling` runs `CheckRenameTools` over an empty list and returns nil.
     The template default is `[]`, so every existing hub, the Python hub that hit this issue included, still starts a symbol-Rename batch with no check and no report.
     That is the unchecked case the entry describes.
   - Evidence: `renametooling.go`, where `CheckRenameTools(rename.Checks, ...)` runs with no branch for `len(rename.Checks) == 0`. `renamecheck.go:338` says "An empty checks runs nothing and returns nil". `template.yaml:3` says "the empty list runs no check".
   - Fix: when `Tools` is non-empty and `Checks` is empty, at least report it before the batch starts, either as a notice in the begin-batch and recover-batch envelope and Weaver's journal, or as a refusal. Alternatively the parent rules that an operator-configured check is enough for D2.

No tool calls made; no throwaway repositories created.
