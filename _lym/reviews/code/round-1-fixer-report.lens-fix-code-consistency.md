```yaml
lens: fix-code-consistency
outcome: reported
```

Task: checked that the F1 and F2 changes agree with the surrounding code and docs.

Findings whose set I left unchecked: none.

1. **LOW**, F2 (the help line removed in `internal/gatecli/cli.go`): the same sentence still stands in the package doc, unchanged.
   - `internal/gatecli/doc.go:34` reads "A manual tier runs only when `--tier` names it, so a tier that spends tokens never starts from a range."
   - F2's premise applies to it too: `listedTiers` in `internal/gatecli/tiers.go:487-491` returns every tier a `--gate` key lists, manual ones included.
   - The sentence sits in the `--tier`/`--upto` paragraph, and its second half is about ranges, but its first half states the general rule F2 called untrue.

For F1, my search of `docs`, `contracts`, `internal`, `cmd` and `tools` (leaving out `docs/research` and `report.go` with its test) found no other text about `tier_runs`, no-verdict runs or `transfer_seconds` that the change makes wrong.

Tool calls:
1. Searched for `tier_runs`, no-verdict and `transfer_seconds` text: my context held only the fixer's narrower search.
2. Searched for manual-tier statements: the context did not show where else the removed rule is stated.
3. Read the lines around `doc.go:34` and searched `docs/gate-farm.md` for report mentions: neither span was in context.
