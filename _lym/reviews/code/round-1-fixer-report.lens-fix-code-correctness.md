```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F2, F3 and test-row changes (fix-code-correctness lens).

No findings.

- **`table.go:519`, the reworded error.** The format string has no stray `%` verbs, and `\"` inside the interpreted string is valid. Take a fragment `seat-test-includer` holding `{{template "seat-directive-advisor" .}}`. `stencilstore.ReadSet` leaves that non-bare action unresolved. `stencil.IncludeNames` then returns it, `len(nested) &gt; 0`, and the new message is returned. The gate's green run confirms the row reaches this branch.
- **Test row "an included block that includes".** The row asserts the substring `carries an include stencilstore did not resolve`. Breaking the check at `table.go:518` would surface the chair-directive error instead, so the row fails. It is a valid red-check.
- **Test row "an unreadable included block".** Its expected text now matches the observed `ReadSet` message. A missing-block failure produces exactly that message, so the row would fail if the error were lost.
- **`recipe.go:161`.** This is a comment-only change.
- **Callers.** `validateStencil`'s signature and return values are unchanged. Only its message text changed.

Notes outside this lens:
- `internal/stencil/stencil.go:33` and `:118` still say "includes resolve one level deep". They belong to the `stencil` package's own rule, so they are out of scope here. The consistency lens may want to weigh them.
- The fixer's two test-row edits go beyond the reviewer's named files, but the pre-fix gate failed on both rows.

Tool calls made: none. Throwaway repositories created: none.
