```yaml
lens: code-correctness
outcome: reported
```

I checked every function and branch the diff changes for correctness. Every case gives the right result, and I have no findings.

| Function or branch | Case run | Result |
|---|---|---|
| `newBoardView` (render.go:416-435) | Ordered entries go in. `parks` is built from the same `entries` slice as `bySlug` and `dependencies`. Returning the literal directly in place of the old `board` variable changes no behaviour. | correct |
| `RenderOrder` → `newBoardView` | A parked project with members. `RenderOrder` (layer.go:198-210) keeps every task, so `Parks` and `bySlug` hold the same set. Every `parkedBy` that `Of` returns is therefore a key of `bySlug`, and the `bySlug[parkedBy]` lookup never comes back empty. | correct |
| `parkText`, case `""` | The unparked task `free`: `Of` returns `("", "")`, so the text is empty. A slug the reading does not hold also returns `("", "")`. A whitespace-only reason is already trimmed to empty at task.go:367. | correct |
| `parkText`, case `t.Slug` | `own` with reason `a\|b`: `**Parked**: a\|b` comes back, with the pipe escaped by `cellText`, so the table row stays whole. | correct |
| `parkText`, entry parked by itself and by its project | `Of` returns the entry's own park first (park.go:34-36), so the reason shows. This matches what `list --text` shows (text.go:96-101). | correct |
| `parkText`, default (project's park) | Member of the parked project `group`: `**Parked** by [P1 Group](project-group.md)`. `projectLink` passes the handle and title through `cellText`, and `projectFile` gives `project-&lt;slug&gt;.md`. `renderFiles` writes a file for every project in `ordered`, including a done one, so the link resolves. | correct |
| `parkText`, nested parked project | Project A is parked, B is an open sub-project of A, and T is a member of B. `Of(B)` resolves to A, so B's facts line shows "Parked by [A]". `Of(T)` walks T → B (not parked) → A and returns A, linking A's file. | correct |
| `parkText`, project chain that loops | A cycle between A and B with neither parked: `Of` stops at the visited set, and the text is empty. | correct |
| `parkText`, `isDone` | A done task in the Done table: `b.entryCell` gets an empty park, and a done project's Done row takes its own branch with no park. | correct |
| `projectFacts` for the root | `Slug == ""` returns before `parkText` is reached. | correct |
| `projectFacts` for a parked open project | The README section and the file header show `… · **Parked**: &lt;reason&gt; · Owner …`. | correct |
| `entryCell` (now a method) | Order is title, then park bullet, then brief bullet, then run fields. Every call site in the Running, Ready, layer, note and Done tables was switched to `b.entryCell`, and no package-level `entryCell` is left in the diff. | correct |
| `renderbody.go` move | The removed and added bodies of `projectBodyLines`, `forEachBodyHeading`, `codeFence`, `atxHeading` and the two constants are byte-identical in the diff. | correct |

The README hides a done entry's park, while `list --text` shows it. That is a choice of behaviour, not a computation error, so it belongs to the scope and affected-set lenses.

Tool calls:
1. `grep` for `RenderOrder` in internal/boardengine: my context did not show whether `RenderOrder` drops any entries, and that decides whether `bySlug[parkedBy]` can come back empty.

I created no throwaway repositories.
