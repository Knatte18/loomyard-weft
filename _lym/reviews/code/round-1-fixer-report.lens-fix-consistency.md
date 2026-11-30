```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the F1/F2/F3/F5 change set against its surroundings.

1. **LOW**: `_lym/landing/summary.md`, `## Tests`, left as it was while `## Change` was rewritten.
   - It says "The table takes a module per row for it; the other rows keep loom." That is now false, because the new row "a fraction set on an integer key is refused" in `TestDispatchSet` also uses `module: "beam"`.
   - It also lists none of the added tests: that refusal row, the `port=abc` row in `TestSetSparse`, or the new `TestSetValues` rows.

2. **LOW**: `_lym/landing/summary.md`, title, "A config --set drops a template tag that cannot decode the value".
   - After F1 the tag is dropped only for text. `1.5` on an int key cannot be decoded by the tag and keeps it.
   - The title contradicts the rewritten bullet below it: "Any other value the tag cannot decode, such as `1.5` on an integer key, keeps the tag".

3. **LOW**: the rewritten doc comments on `scalarSetTag`, `SetValues` and `SetSparse` (`set.go`, `layers.go`) do not quite match the code for a value that is not a scalar.
   - `scalarSetTag` returns `!!str` early when the value fails to parse or parses as a non-scalar (`err != nil || ... Kind != yaml.ScalarNode`). So `[a]` or `{a: 1}` set on an int or bool leaf is written as text.
   - The docs say a value is written as text "when it resolves to text, and otherwise keeps the tag". `scalarSetTag` says "Any other such value keeps leafTag, so a load refuses it". `[a]` resolves to a list, yet it does not keep the tag.

The other cross-references agree: the three F5 sentences (`set.go`, `layers.go`, `doc.go`), the `setPerNameEntryLeaf` doc, the "null leaf tag" comments at the `scalarSetTag("!!null", …)` call sites, and the test header comments. The summary's "Design decisions" example (`abc` on an integer key) still holds. Its "a value no key takes is still refused" claim belongs to F4, so I did not weigh it.

Tool calls:
- One `git grep` over `*.md` and `*.go` for other statements of the tag rule, since my context had not searched outside the edited files. It found no stale twin.
