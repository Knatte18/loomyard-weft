```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes through concrete inputs.

**Cases run**

- `AheadCreates`, Declarations collection (`internal/planparser/ahead.go:61-66`):
  - Handle `plan:sub#Widget` with head `type Widget struct{}`: the key is `sub#Widget` and the head is kept. Correct.
  - Handle with no `plan:` prefix: this cannot be reached. `splitHandleDeclaration` (`internal/planparser/handle.go:28`) admits only `plan:` handles into `Declarations`. Correct.
  - Body that does not parse: skipped, which matches how `add` treats Refs. Correct.
  - The same member created by two dependencies: the last plan's head wins. Plan order comes from `snapshotSlugs`, sorted at `internal/loomshed/aheadcheck.go:161`, so the result is deterministic. Correct, and consistent with Refs, which collapse duplicates the same way.
  - Empty plans: returns an empty map. Correct.
- `AheadScope.Declaration` (`ahead.go:73-79`):
  - nil scope: `"", false`. Correct.
  - Scope whose `Declarations` map is nil (a hand-built literal): the nil-map lookup gives `"", false`. Correct.
  - Hit and miss lookups: correct.
- `renameOldSymbol`, ahead branch (`internal/planglyph/handle.go:151-155`):
  - Go type `sub#Widget` with head `type Widget struct{}`: the symbol is built from the head with Kind unset. `renameDeclSource` skips the var and const arms, and `isInterfaceMethod` is false. `renameSignature` gives `type Gadget struct{}` under unit `sub`. Correct.
  - Go method `sub#Counter.Count` with head `func (c *Counter) Count() int`: the search starts after the receiver, giving `func (c *Counter) Tally() int`. Correct.
  - Go var with head `var X int` and Kind unset: `renameSignature` gives `var Y int`, which is still a one-name spec. Correct.
  - C# member with Kind unset: `renameCSharpDecl` (`csharphead.go:271`) takes the non-field path and replaces the declared name in place. For a field or const head such as `public const int Max = 5` it produces `public const int Limit = 5`, a valid one-declarator head. A constructor head is still refused. Correct.
  - `ParseRef` fails, or Old is a self glyph: the code falls through to the quarry path, so a plan written ahead of nothing behaves as before. Correct.
- `renameOldSymbol`, quarry path (`handle.go:157-188`):
  - Old not in results and `Ahead.Creates(oldRef)` true: the new "rename it once that dependency merges" detail. Correct.
  - Old resolved NotFound with nil `Ahead`: `Creates` on a nil scope is false, so the default detail is unchanged. Correct.
  - Ambiguous and partitioned: the partitioned detail, unchanged. Correct.
  - Ambiguous, not partitioned, and ahead-created: the `else if` is skipped, so the default "did not resolve found" detail stands. This matches the old behaviour. Correct.
  - Found with no Symbols: the self-glyph detail, unchanged. Correct.
  - Found with one symbol: returns `Symbols[0]` as before. Correct.
- `renameDeclSource` refactor (`handle.go:89-134`): on `!ok` it returns `renameOldSymbol`'s finding verbatim, so no finding is lost or misreported. The C#, var/const, interface-method and `renameSignature` paths are unchanged downstream. Correct.
- Status-check exclusion for an ahead-created Old (`planglyph.go:390`): a declaration handle also lands in the Create group's `refs` (`parse.go`, `parseCreateField`). So `Creates(oldRef)` holds and the resolve pass's status check skips it. Path-missing on `p.Old` is covered by `CreatesPath` of the created unit. Correct.

**Findings**

None in this lens.

Outside this lens: after a dependency card binds its handle (the `plan:` prefix is stripped), its Create sub-bullet no longer passes `splitHandleDeclaration`. That would drop both the Ref and the head from the ahead scope. If it is real, it predates this diff and applies equally to the existing Refs.

**Tool calls**

1. `parse.go` `parseCreateField` and the opening of `BindHandles`, plus a grep for `snapshotSlugs`. My context lacked the Create grammar's handling of declarations and the order of the snapshot plans.
2. `splitHandleDeclaration` and `snapshotSlugs`' sort. My context lacked whether non-`plan:` handles can enter `Declarations` and whether plan order is deterministic.

I created no throwaway repositories.
