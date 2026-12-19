```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, tests, docs and cross-references.

Finding sets left unchecked: none. The API and caller set (F1) and the cap-description set (F1, F3) were searched. The other findings are single sites already in context.

1. LOW. `cmd/testtiming/redundancy.go:40`, the `redundancyRunMemory` comment. F3 is only partly applied here: the first sentence still says the constant "caps the memory of the redundancy measurement's process tree". On a scopeless host it limits each process alone, as the rewritten package doc in `main.go` and the `runRedundancyCapped` doc comment both say. Only the last sentence was qualified.
2. LOW. `_lym/landing/summary.md`, Design decisions, first bullet: "Each test run alone stays in its own capped scope, outside this one". This is the twin of the comment sentence F3 had rewritten. Only the bullet's opening sentence gained "On a scope host"; elsewhere a test has a data-segment limit and no scope (`memorycap_linux.go`, `runDataLimited`).
3. LOW. `_lym/landing/summary.md`, `**Blast radius:** testtiming`. The fix adds the exported `proc.RunMemoryCappedVia`, routes `RunMemoryCapped` (also used by `internal/testcover/runner.go:232`) through it, and edits `internal/proc/doc.go`, so the change now reaches `proc` too. Behaviour for the existing caller is unchanged.

Tool calls:
- grep for other descriptions of the redundancy cap in Go, markdown and YAML: my context held only the changed files.
- grep for references to `RunMemoryCapped` and `StartFunc` outside tests: the parent's caller search predates the new function.
