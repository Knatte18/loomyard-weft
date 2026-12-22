```yaml
lens: fix-code-correctness
outcome: reported
```

Task: code-correctness check of the fix's changes.

no findings

- `set-deps --help`: the new `user` note clause matches `metBelow` (a note's wait is met when `isUserStep && isDone`; a removed entry also meets it).
- `labels --help`: both `withUserType` and `withSketchType` add their type at load, as the new sentence says.
- `SKILL.md` handle sentences: they match `resolveLookup` and the `upsert` refusal of `handle`.
- `list --text` usage, `entry-types` Short and the `specs.go` comments: no caller or test depends on the old strings, on what I searched. No tests were added or changed.

Tool calls:
1. Grep for the old help strings in `.go` and `.md` files, because my context did not show their other users. The only hit is `find`'s unchanged `--text` usage.
2. Read `withUserType` and `withSketchType`, because my context held only the review's citation.

No throwaway repositories were created.
