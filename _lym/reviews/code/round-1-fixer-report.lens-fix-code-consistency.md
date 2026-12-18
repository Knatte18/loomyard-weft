```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Checked, all consistent with the change set:
- **F1 set (rows that name unrun modules).** `namesUnrunNestedModules` is set on the `ScopeWhole` entry alone. `nestedModuleDirs` is the only reader of it, and `run.go:156` is its only caller. The `scope.go:117-119` comment on `unrunNested` ("when the scoper runs none of them") and the `nestedmodules.go:65` comment both still hold. `doc.go:233-235` names the `none` scoper only, as the review said to keep it.
- **F1 behavior on other rows.** Rows without Go's extras and without the flag now get empty maps and no `go.mod` read. This matches the "as before the change" the review asked for.
- **F2 and F3.** Each finding names one test, and each has one edit site. The farm-case comments and the `refusedAt` removal agree with each other. The F3 step reads `g.stdout`, as sibling steps do.

LOW, no action: the `ScopeWhole` doc line in `internal/langtable/langtable.go:32` doesn't mention the nested-module notice. A symbol comment shouldn't point at another symbol anyway, so I'm not raising it.

Calls made (1):
1. `grep` over `internal/gatecli` for `unrunNested`, `untested` and `nestedModuleDirs`, plus a read of `scope.go:112-120` and a search of `doc.go`. I needed every reader and doc site of the changed symbols, and my context lacked them.

No throwaway repositories created.
