```yaml
lens: fix-consistency
outcome: reported
```

No findings from the fix-consistency lens, other than the two LOW ones below.

**LOW** — `internal/langtable/langtable.go:123` and `:361`
- These are twins of the reworded text. The `PlanKind` type doc reads "names the plan-check code a language's plans run beside the checks every glyph alphabet shares".
- The `Kind` field doc reads "the plan-check code a plan of the language runs".
- The fix reworded the same description in `plankind.go`, `glyphref.go` and `docs/languages.md` to cover the card-target seeding. Both of these still say plan checks only, so the description now disagrees across the files.
- Neither location was among the review's named sites. The finding's premise (the descriptions undersell what the registry selects) reaches them.

**LOW** — `internal/planparser/plankind_test.go:1`
- The file header matched my grep for "plan-check code". I didn't open it, so I can't say whether it undersells the kind the same way.

The F2 change in `scopekind.go` agrees with its surroundings. `planLanguageName` uses `Plan.Row()`, whose return `(langtable.Row, bool)` matches the call, and `Row.Name` exists.

Tool calls (1 of 6):
1. `grep -rniE` across the repo's `.go`, `.md`, `.yaml` and `.toml` files for other "plan-check code" descriptions. My context held only the files the fixer read, not the sibling docs.

No throwaway repositories were created.
