```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set for agreement with its surroundings (fix-consistency lens).

**Findings**

- **LOW** — `_lym/landing/summary.md`, `## Tests` section (lines 33-35). It says the step "sets a local `darn` key" at each status and that "the first two are refused and leave the file unchanged".
  - Round 1 also added an editor-save dispatch to the same step (`configcli_integration_test.go`), so the description no longer covers everything the step drives.
  - The `## What changes` and `## Design decisions` sections already name the editor, so the Tests section is the one twin left as it was.
  - The `fix` for F4 did not ask for this, so the gap is minor.

**Checked, no finding**
- The grep for the old "override set while the run starts survives" wording returned no hits in the Go or markdown files under `internal`. The only remaining statement is in `internal/configcli/doc.go:64-66`, which says the refusal covers `--set`, `--unset` and the editor save, as the code now does.
- The new `battenshed` doc.go sentence and the `deps.go` `RemoveLocalOverrides` comment agree. Both say that a key set in a file Seed-Child made is lost on its next Call.
- The `seamchild.go` hunk and the rewritten summary bullet match.
- The F3 message names the board directory and a way forward. It is the only error path in `refuseLocalWriteBeforeSeedChild` without one, and the summary does not mention it.

No throwaway repositories created.

**Further calls**
1. `grep` over `internal` for stale "survives" or "wait" wording and a read of the `internal/configcli/doc.go` Seed-Child lines, since my context held neither.
