```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what it forces outside the changed lines.

**Affected-set list**

- **`nestedModuleDirs` now returns `(nested, unrun)`**
  - Its only production caller is `run.go:156`, which the diff updates. No test calls the function: `grep -rln` finds it nowhere else. Covered.
- **New field `scope.unrunNested`**
  - `scope.forTier` (`scope.go:123`) copies the struct, so the field reaches every tier's share. Covered.
  - `scopeInvocations` reads only `nested`, which the diff swaps in a local copy in `unrunNestedLine`. Covered.
  - The green record (`green.go:415,431`) gets `nested` alone, which is empty under a row without Go extras, as it was before the diff. Unchanged and covered.
- **New stderr line from `unrunNestedLine`**
  - The two new rows in `tiers_test.go` assert it. Covered.
  - `doc.go:233-235` describes it, but only under the `none` scoper. See finding 2.
  - It names the key as `keyName(scoperKey)`, which follows `PATTERN-config-key-names`. Covered.
  - The `cli.go` help text has no nested-module wording to update. Covered.
- **Who gets the line's way forward ("set gate.scoper to go")**
  - The repository's registry for this concern is `scopeKinds` in `scopekind.go`, field `guardsWayForwardSetsScoper`. It gives that advice only for `ScopeWhole`, documented as "a kind that derives no targets of its own".
  - The diff doesn't use that registry: it gates on `GoExtras()`. See finding 1.
- **The "go.mod unreadable or unparsable" note is now printed only under Go extras**
  - Under other rows the old code returned before reading any `go.mod`, so it printed no note either. No reader changes. Covered.
- **`redialSignal` now drains every line after the first**
  - Its doc comment is updated in the diff. Its callers in `farmchoice_test.go` are covered.
- **`planparser` Rename row**
  - This is test-only. `CardPackages` (`targetdirs.go:106`) is unchanged, and the fix is on the base (`9fbeb3d06`). Covered.
- **Commit messages and departures**
  - Commits `2a1dc6b` and `06c9657` carry `Root-Cause:` trailers that name the defect the diff removes.
  - No commit carries a `Pattern-Departure:` trailer, and no PATTERN changes are declared.
  - Commit `5742fb0` is test-only and its message matches the diff. Covered.
- **Stencils**: none are touched or affected.

**Findings**

1. **MEDIUM**, design, `internal/gatecli/nestedmodules.go:30-33` and `:77-78`
   - The unrun-nested line fires for every row without Go extras: whole, but also the dotnet, python, typescript and rust rows. It tells each of them to set `gate.scoper` to `go`.
   - The repository keeps that per-kind decision in `scopeKinds`, with `guardsWayForwardSetsScoper`. That flag is true only for `ScopeWhole` (`scopekind.go:44-46,60`), and `planTierRuns` (`tiers.go:273-276`) reads it for the guards refusal.
   - So a non-Go-language hub whose tier module has a `go.mod` with directory replaces would be told to switch its whole language row to `go`. That goes against `PATTERN-language-table` ("code only behind a declared kind … one registry per concern") and beyond the record, which asks this only "when the scoper is `none`".
   - Fix: gate reading and reporting the unrun modules on the `scopeKinds` entry, either the existing `guardsWayForwardSetsScoper` or a new field set for `ScopeWhole` alone, not on `!GoExtras()`.
   - Evidence: `scopekind.go:44-46,59-66`; `nestedmodules.go:30-33`; `tiers.go:272-276`.
2. **LOW**, consistency, `internal/gatecli/doc.go:233-235`
   - The package doc places the new line under the `none` scoper alone, but the code emits it under every row without Go extras (`nestedmodules.go:24-25`, "Under any other scoper they are unrun").
   - The doc and the code describe different sets of hubs. Whichever way finding 1 is settled, one of them must change to match the other.
   - Evidence: `doc.go:233`; `nestedmodules.go:24-25,30-33`.

**Tool calls**

1. Grep of `docs/`, `_lym/specs`, `internal/`, `cmd/`, `pattern/` and `PATTERN.md` for nested-module wording, plus the `scopekind.go` registry entries. Context lacked the doc, help and stencil readers and the registry's field doc.
2. Grep of `redfirst.go` and `scopes_integration_test.go` for nested and none-scoper use. Context lacked these other readers of nested modules.

I created no throwaway repositories.
