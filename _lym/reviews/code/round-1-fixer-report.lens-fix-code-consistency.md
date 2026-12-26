```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its sibling docs, comments and tests.

**Sets left unchecked:** F7 (I did not search the test diff again for other loosened checks). F5 is the parent's.

**Findings**

1. **MEDIUM**: the F2 fix never lists a directory for a dotted unit.
   - Changed text: `cardTargetFiles` in `internal/gatecli/tierlanguage.go`, and the new `docs/languages.md` sentence "a card target that names a symbol counts for every file of its package directory" (also `internal/gatecli/doc.go:220`).
   - `hasFileExtension` (`internal/planparser/normalize.go:98-104`) only checks for a `.` in the last path segment. `RefFile` therefore returns a unit such as `shapes.circle` or `NORCE.Models` as a file, the loop `continue`s, and `unknown` is never set.
   - So for a python card on `shapes.circle#Circle.area`, or a C# card on `NORCE.Models#Foo`, a tier of another row with matching `input_paths` still runs nothing. This comes from reading the code; I ran no test.
   - `seedOfOtherLanguage` calls the same `RefFile`, so such a symbol also seeds a `File` instead of a `Language`. That part predates this fix.

2. **LOW**: F11's set is incomplete. These comments still tie Go's extras to the hub's own row:
   - `internal/gatecli/run.go:799`: "On a hub whose language row takes Go's extras, it prints a started line". `run.go:122` uses `cfg.GoExtras()`, which any of the hub's languages satisfies, and `internal/gatecli/doc.go:681` states it per tier.
   - `internal/gatecli/tierrun.go:252` and `internal/gateslot/doc.go:41` use the same wording.
   - `internal/loomcli/hardenwiring.go:270-272` uses it too, with "On a hub of another language" as its counterpart.

3. **LOW**: `internal/gatecli/stepsdoc.go:96` says "The guard scan needs the `go` scoper", and `:135` says "The scope needs the `go` scoper" of marked keys. The reworded refusals (`marked.go`, `tiers.go`) now say a tier of the go row is enough.

4. **LOW**: `internal/gatecli/doc.go:221` says a `--card` call "skips a member symbol of another language of the hub", with no exception. After the F1 fix, a row with no source extension does not skip it.

**Tool calls (6 of 6)**
- grep for texts tying Go extras to the hub's row: my context held only the sites the review listed.
- grep for twins of the seed, `covers` and `input_paths` statements: the sibling docs were not in context.
- grep of `stepsdoc.go`, `template.yaml`, `run.go`, `tierrun.go` and `hardenwiring.go`: needed to judge the hits against the code. The `template.yaml` pattern failed as too complex, so I did not check that file for scoper wording.
- grep of docs for `--card` scope statements (the F9 set): not in context.
- grep for `hasFileExtension`: its body was not in context.
- The same call also read the two `stepsdoc.go` passages, which had only shown as single lines.

No throwaway repositories created.
