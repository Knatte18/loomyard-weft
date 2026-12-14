```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked its callers, tests, docs and rule documents.

**What each change reaches, and whether the diff covers it**

- **New scope kind `ScopeRustCrates` and its name `rust-crates`** (`langtable.go`, `languages.yaml`). Covered:
  - the registry entry in `gatecli/scopekind.go:65`, which the existing per-kind check in `scopekind_test.go:28` exercises;
  - the rust row's assertion in `langtable_test.go:43`;
  - the undeclared-kind test, which now uses `zig-modules`;
  - the scope row in `docs/languages.md:188`.

  Not covered: `internal/gateslot/template.yaml:56` still says "rust and none run every tier whole".
- **Rust row's scope moves from whole to a narrowing kind.** Every reader of `row.Gate.Scope` was checked:
  - `FlagDiffOnlyNarrowing` (`reinterpret.go:261`) now acts on rust hubs. This is covered, because the new reinterpretation calls it. The DiffOnly reinterpretation shipped before the rust row (fea0f1f83 vs 0a0c9b06d), so no hub gets its lines twice.
  - `narrowDiffOnlyTiers` and `narrowTiersByDir` (`scope.go:682–752`) are generic over `diffShare`. Covered.
  - `NarrowingTrusted` (`gateslot/language.go:59`): the rust row has no `narrowing` key, so it stays untrusted, the same as python, typescript and dotnet. Not a defect.
  - `--guards` refusal (`tiers.go:267`): `guardsWayForwardSetsScoper` is false, so the refusal names the scoper, which matches `gatecli/doc.go:309`. Covered.

  Not covered: `internal/gateslot/template.yaml:19` still says a `diff_only` call "runs it whole under the none or rust scoper".
- **Preset tier0 command and `all_targets`** (`languages.yaml`). Covered:
  - `configcli/preset_test.go`;
  - the YAML example in `docs/rust-hub.md`;
  - the `all_targets` refusal in `gateslot/tiers.go:280`, which the preset satisfies.

  No other file holds the old command string; the grep found only `reinterpret_test.go`, which is intentional.
- **New reinterpretation `RustCratesNarrowingReinterpretationID`.** Covered:
  - its registration in `configreg.go` and the order test in `configreg_test.go`;
  - hubreconcile's marker mechanism (`MarkReinterpretationsOnFirstWrite`, so fresh hubs are not flagged);
  - its own test in `reinterpret_test.go`.

  Partly wrong: the DiffOnly line it reuses is worded for test-selecting scopers (see the fourth finding).
- **New package `internal/rustimpact`** (process spawn, tests). Checked against the patterns:
  - PATTERN-child-processes: the cargo spawn is logged and waited on (`workspace.go:897–899`). Covered.
  - PATTERN-test-isolation: `testmain_test.go` uses `tmuxkit.Main` and `HermeticGitEnv`. Covered.
  - PATTERN-test-speed: `derive_test.go` is tier0 and spawns nothing; the integration test is tier1 and skips naming the missing cargo. Covered.
  - PATTERN-language-table: no row file-name literal appears in production code, since the base names are read from the row. Covered.
  - PATTERN-cwd-resolution: no `lymcwd` import. Covered.
  - `docs/overview.md` package tree and scoper sentence. Covered.
- **`gatecli` docs** (`doc.go`, `scope.go`, `rustscope.go`). Covered. `redfirst.go:97` lists only the dotnet, python and typescript scopers, which is still correct because the rust red-first stays `none`.
- **`docs/rust-hub.md` prose.** PATTERN-config-key-names is violated (see the first finding).
- **Commit messages.** There are no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers, and none is needed: the langtable test swap from `rust-crates` to `zig-modules` keeps the same assertion, so nothing is loosened. Covered.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

**Findings**

1. **BLOCKING · consistency · `docs/rust-hub.md:30` and `:61–62`**
   - Summary: under PATTERN-config-key-names a config key named in a doc must be spelled out in full, but the new prose writes "its `all_targets`" and "the `finalize` key" in short form. The full forms are `gate.tiers.<tier>.all_targets` and `gate.gates.finalize`.
   - Evidence: lines 30 and 62 of `docs/rust-hub.md` in the diff (diff lines 52 and 62).
   - Note: `docs/dotnet-hub.md:48` already uses bare `all_targets`, but that does not exempt new text.
2. **MEDIUM · consistency · `internal/gateslot/template.yaml:56`**
   - Summary: the `gate.scoper` comment still says "rust and none run every tier whole and leave red-first unjudged". The template is embedded as the gate config's text (`configtemplate.go:9`), so operators read a scoper description that is now false.
   - Fix: say that rust derives the Cargo workspace crates a change reaches and their dependents.
   - Evidence: `template.yaml:56`.
3. **MEDIUM · consistency · `internal/gateslot/template.yaml:19`**
   - Summary: the `gate.tiers.<tier>.diff_only` comment still says a call "runs it whole under the none or rust scoper". The rust scoper now narrows a `diff_only` tier through `rustDiffShare`.
   - Evidence: `template.yaml:19` and `scope.go:702`.
4. **LOW · design · `internal/gateslot/reinterpret.go:321`**
   - Summary: on a rust hub, the line reused from `FlagDiffOnlyNarrowing` tells the operator a `diff_only` tier now runs "over the tests the diff from the merge base reaches". The rust scoper selects crates, not tests (`rustimpact/doc.go:763`), so the flagged line misstates the new meaning.
   - Evidence: `reinterpret.go:286` (the line's wording) and `reinterpret.go:321` (the call).

Tool calls:
1. Grep across the repo for leftover old-preset or "rust runs whole" wording: my context had no repo-wide search for stale descriptions.
2. Grep for scoper lists in gatecli, gateslot and docs that might leave rust out: my context lacked the other lists that enumerate scopers.
3. Grep for `rust` in the gatecli and gateslot docs, `gate*.md` and `languages.md`, plus the template's embed site: needed to confirm whether the template reaches operators and whether any other doc still describes the rust row as whole.

I created no throwaway repositories.
