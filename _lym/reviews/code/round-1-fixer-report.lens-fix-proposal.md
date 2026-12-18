```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- F2 (`internal/seatengine/table.go`, `table_test.go`): the proposal holds.
  - The check still triggers for a non-bare include inside a fragment. The reworded row passes the gate with `{{template "seat-directive-advisor" .}}` in the fragment.
  - The new message's "way forward" is accurate against `fragmentLevels = 2` in `internal/stencilstore/engineblock.go:30`.
- F3 (`internal/shedrecipe/recipe.go`): the new comment holds. It names no readers and matches how the field is used.
- Out of scope, not a finding: `internal/stencil/stencil.go:33` and `:118` still say "includes resolve one level deep". That is `stencil` package's own single-level rule, and the review did not ask for a change there. The review's F2 concerned only the `seatengine` message.

Tool calls: one `grep` on `internal/stencil/stencil.go` and `internal/stencilstore/*.go`. My context lacked other places that state the nesting depth. No throwaway repositories created.
