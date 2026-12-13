```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings.

Sets left unchecked: none.

1. **MEDIUM**: `_lym/landing/summary.md`, "The piecer's verdict did not parse" (the bullets after "it reads the file line by line"), which the F1/F2 change did not update.
   - The text says a line starting with `verdict:`, `verb:`, `why:` or `question:` sets that field to the rest of the line, and "any other non-blank line continues the field above it".
   - `parsePiecerVerdict` now lets only the first line of each key set the field. A later key line continues the field above it, and `verdict` and `verb` are also YAML-decoded, which drops quotes and comments.
   - The same file's "## Tests" section says `TestPiecer_RunNotice` "gets a row", but the change now adds two (the colon row and the decode/first-key row).
   - F8 edited this file only on the Blast radius line. If it is changed, `lym loom validate-description` needs a rerun.

2. **LOW**: `docs/overview.md`, the F7 insertion at about lines 1558-1559.
   - The two new sentences sit between the `paused` sentence and "`lym loom resume` wakes a halted run's live, parked driver through the same branch."
   - "The same branch" now reads as the `parked` refusal just described. It also puts "a run parked at a dependency wait row" directly before "parked driver", which is a different state.
   - Moving the two sentences after the `lym loom resume` sentences, or after "`lym loom resume` never spawns an LLM driver.", fixes it.

I found no other disagreements:
- `internal/dobbyengine/doc.go:278` still holds for the new reader.
- `internal/loomcli/doc.go:107` already names `parked`.
- The sites naming `ErrChildDriverStarting` now agree on `ErrChildParked` where they list yielding refusals.

Tool calls:
- `git grep` for `driver_starting` and `ErrChildDriverStarting`: to find parked twins, since my context held only some of the sites.
- `git grep` for piecer verdict and park wording: to find docs describing the reader or the park that the fixer had not opened.
- `Read internal/dobbyengine/doc.go:272-285`: the grep showed only one line of the fallback description.
- `git grep` for `owned_elsewhere` and `driver_not_parked`: to find other lists of refusal kinds (F6, F7).

No throwaway repositories created.
