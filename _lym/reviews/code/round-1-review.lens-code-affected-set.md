```yaml
lens: code-affected-set
outcome: reported
```

**Per change: affected set, covered or not**

1. **Format step moved after the gate (`WithFormatStep` deleted, `WithFormatStepOnDone`/`WithFormatStepOnFix`, `Env.FormatStep` gains ctx)**
   - Callers: `entries_darnwrite.go`, `entries_implementer.go`, `entries_samplersession.go:56`, `entries_multillm.go`, `entries_burler.go` (and HardenFix via `newBurlerFixProducer`) — covered.
   - Shipped `verify` rows in `contracts/recipes/*.yaml`: Darn-Write and Code-Burler-Fix only — both wrapped — covered.
   - `FormatStep` writers: `loomcli/wiring.go:959`, `envkit.go:471` — covered.
   - Docs: `loomshed/doc.go`, `loomcli/doc.go`, `recipe.go`, `entries_gate.go` doc, `gateslot/config.go`, `gateslot/doc.go`, `template.yaml`, `docs/languages.md`, `docs/overview.md`, `battencli/wire_seams_test.go` — covered.
   - Stencils/specs in `contracts/stencils`, `contracts/specs`: none describe format-step timing (twill `format_step` marker is unrelated) — covered.
   - No leftover `WithFormatStep(` / `switchedByGateFormat` references anywhere — covered.
2. **Posted notes line changed to "the format step left work undone"** — no other test/doc/stencil asserts the old "left files unformatted" text — covered.
3. **Formatted-trees record semantics widened to import removals** — `sourceformat/doc.go` gains "Other rewrites" section; `formatted.go` reworded; `gatecli/doc.go`, `green.go` comments reworded; `docs/dotnet-hub.md:141` ("the format step alone") still true; `gatecli/green_test.go:83` subtest name still says "formatting alone" but its behaviour is unchanged — covered.
4. **`sourceformat/format.go` program-run moved to `tool.go` (`Tool`)** — `cmd/lym/verifiedtree_test.go` allowlist entry updated; `PATTERN-gate-slot.md` never listed the sourceformat site (pre-existing gap, not caused by this diff) — covered.
5. **`underTestdata` exported, `nearestProject` → `dotnetimpact.NearestProject`** — all callers migrated (grep shows no old refs); test moved with it — covered.
6. **New `import_remover` kind** — `langtable.go` parse + tests, `languages.yaml` dotnet row, `removers` registry + coverage test, `pattern/PATTERN-language-table.md` registry bullet, `docs/languages.md` plan-group bullet, registry table row and "Adding a kind" list — covered.
7. **New `gate.unused_imports.remove` / `.leave_paths` keys** — config struct + decode, `ConfigSpec` categories (dotted form matches `risk.high_paths`, `farm.enabled`), cross-pair doc line, `template.yaml`, `gateslot/doc.go`, `docs/dotnet-hub.md`, `loomcli/doc.go`, `docs/overview.md`; step note renders the build key via `gateslot.BuildKeyName()` per PATTERN-config-key-names — covered.
8. **New `gatecli.BuildWorktree` / `worktreeBuild` refactor** — red-first checkout caller migrated; `gateslot/doc.go` non-tier slot-holder list updated per PATTERN-gate-slot; spawn/end logged per PATTERN-child-processes — covered.
9. **Declared PATTERN changes** — directive declares none; the language-table registry bullet landed anyway.
10. **Commit messages** — no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in range; none needed for this lens.

**Findings:** none.

Tool calls:
1. Grep of the repo for stale wording ("left files unformatted", "formatting alone", "before each verify gate") and docs naming the gate config keys and stencils/specs mentioning formatting — the manifest's greps covered only Go/doc "format step" mentions.
2. Read `internal/sourceformat/doc.go` in full and grep for other format-commit wording — only the diff hunk of doc.go was in context.
3. Grep stencils/specs for format wording around gates and the dotted gateslot key constants — to check stencil wording and the form of the new category keys.

No throwaway repositories created.
