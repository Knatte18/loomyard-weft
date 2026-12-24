```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposed changes (F1–F5) as they were carried out.

**LOW**, `internal/yamlengine/doc.go` layer-operations lead-in (F5): the colon that introduces the list of all layer operations now ends the sentence about `wholeEntries`.
- Evidence: the text reads `// [Merge], [Strip], [LeafPaths] and [AnnotateLeaves] also take a wholeEntries flag:`, and the list under it includes `[SetSparse]`, `[Prune]`, `[RemoveKeys]` and `[DropTemplateEqualNames]`.
- A reader takes it as the list of operations that take `wholeEntries`, which is false for those four.
- The reviewer's own wording put the colon there. Ending that sentence with a period and giving the list its own lead-in would resolve it.

**LOW**, `internal/yamlengine/layers.go` `SetSparse` docstring (F2): the split sentence `// Otherwise it is a string.` can be read as "when `P` has a shape, the value is a string".
- Evidence: it follows `// Where P has no shape, its value is a YAML flow mapping or list when its first non-blank character is { or [.`
- The shape lines further down contradict that reading: a `{`/`[` value becomes a mapping or list, and a number gets its own tag.
- "Any other such value is a string." would close it.

No finding on F1, F3 or F4. For F1, I checked `Plan`: `Overflowed` is `fromHome && i != start`, or true for the untiled last-desktop case. So a window with no home that passes full desktops does take the desktop it lands on, as the new text says.

Calls made (no throwaway repository created):
- `grep` on `internal/kwinplace/plan.go`: how `Overflowed` is set was not in context. The file does not exist, so it returned nothing.
- `grep` of `func Plan` and `Overflowed` in `internal/kwinplace`: same need, and it found them in `planner.go`.
