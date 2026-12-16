```yaml
lens: code-scope
outcome: reported
```

**Decisions (Goal points of the board entry; the record has no Added after Discussion entries):**
- G1 — The step runs after the gate; a failed gate leaves the files as the agent wrote them.
- G2 — The gate's pass carries over to the formatted tree, through the existing formatted-trees record.
- G3 — C# gains a step removing unused imports in the branch-changed files: `dotnet format style --diagnostics IDE0005 --severity info --include <files>`, run at the same point as formatting, a step of its own with its own switch.
- G4 — Safety of the import step: build once, no tests; on pass commit and carry the pass; on fail put the files back and add a note, no agent; the hub names paths the step leaves alone.

**Changes → decisions:**
- C1 Format step moved after the row's gates (`loomshed/formatstep.go` new, `formatgate.go` deleted, `shedrecipe/entries_format.go`, `entries_gate.go` drops `WithFormatStep`, `formatWhenDone` wraps in `entries_darnwrite.go`/`entries_multillm.go`, `formatWhenFixed` in `entries_burler.go`, implementer swap guard-pass-then-format, `recipe.go` doc) → G1.
- C2 `FormatStep` signature gains ctx (`recipe.go`, `envkit.go`, tests) → forced by C8 (import step needs ctx).
- C3 `sourceformat` `Tool` + `CommitRewrite` extraction and the `formatted.go` doc rewording → G2/G3 (the import step commits through the same record).
- C4 `internal/unusedimports` package (step, remover registry, doc, tests) → G3, G4; langtable `import_remover` kind, `languages.yaml` row, PATTERN-language-table registry line, docs/languages.md, docs/dotnet-hub.md, docs/overview.md → G3.
- C5 gateslot `unused_imports.remove` / `leave_paths` keys, template, doc.go, `BuildKeyName`, `buildKey` constant → G3 (own switch), G4 (skip paths).
- C6 gatecli `worktreeBuild` / `BuildWorktree` and the refactored red-first build, its integration test → G4 (build once); `nearestProject` → `dotnetimpact.NearestProject` with its test moved → forced by C4 (remover needs a file's project).
- C7 gatecli `doc.go` and `green.go` comment rewording ("format step" for "formatting alone") → forced by G2/C3.
- C8 loomcli `switchedByGateConfig` (removal then formatting, each behind its own key) → G3.
- C9 `cmd/lym/verifiedtree_test.go` allowlist entry renamed to `sourceformat/tool.go` → forced by C3.
- C10 `battencli/wire_seams_test.go` reason text → forced by C1.
- C11 notes line "left work undone" → forced by G3 (notes now carry import notes too).
- C12 gateslot `config.go` category map realignment → forced by C5.

**Decisions → changes:**
- G1: C1 (and C10).
- G2: C3, C7 (`CommitRewrite` records the pair via `RecordFormatted`).
- G3: C4, C5, C8 — with one deviation in the command (F1).
- G4: C4 (build once, only when an import was removed; pass → `CommitRewrite`; fail → `putBack` + note; `Leave` from `gate.unused_imports.leave_paths`), C6.

No change lacks a trace; every decision is built.

**Findings:**

- **F1** — Severity: MEDIUM — Class: decision — Location: `internal/unusedimports/remover.go:74` (`dotnetStyleRemovals` words)
  - Summary: The board entry names the command `dotnet format style --diagnostics IDE0005 --severity info --include <files>`; the diff runs `dotnet format style <project> --diagnostics IDE0005 --severity hidden --include <files>`, changing the severity from `info` to `hidden` and adding a project argument, with no Added after Discussion entry licensing either.
  - Evidence: decision record Goal item 3 (the command); `internal/unusedimports/remover.go:74` (the words); `_lym/landing/summary.md` "Design decisions" gives the writer's reason (at `info` the command exits 0 and removes nothing); `docs/dotnet-hub.md` added lines 35–38 repeat it.
  - Fix: leave the code in place (reverting to `info` would, by the writer's account, make the step remove nothing) and defer to the run's parent to rule that `--severity hidden` and the project argument are accepted.

Not raised: the entry's "Not tested" section says the step's time on a large solution should be measured first; the diff measures nothing but ships the step off by default (`template.yaml` `remove: false`, summary "Off by default"). That section is a note in the report, not an expected behaviour, so it is no finding.

Tool calls: none. No throwaway repository created.
