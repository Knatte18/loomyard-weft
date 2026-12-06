```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Checked sets:
- **F1 and F2 (ratchet).** Both files are back at their ratchet counts (`tierrun.go` 1089, `wiring.go` 1668), and the fixer's run of `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passed, so no other ratcheted file shows up in it.
- **F3 (spec wording).** No other "default language" wording remains in `contracts/` or the non-test `partsparser` sources.
- **F5 (hub language reaching `Validate`).** The only two callers of `partsparser.Validate` are `NewPartsGate` and the validate-parts verb. `NewPartsGate` is built only in `internal/shedrecipe/entries_gate.go:262`, from `env.HubLanguage`. `wiring.go:1000` is the only place that sets `HubLanguage`, and the verb reads the same `c.env.HubLanguage`.

Tool calls:
1. One `grep` for "default language" over `contracts/` and `partsparser`, then `Validate` and `NewPartsGate` callers, then `Language().Name` users: my context lacked a repo-wide caller search.

No throwaway repositories created.
