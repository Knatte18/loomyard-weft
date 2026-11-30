```yaml
lens: fix-consistency
outcome: reported
```

Task: checking that the F1 change set agrees with its surrounding text (fix-consistency).

1. **MEDIUM** — `contracts/specs/loom-plan-checks-spec.md` (`rename-old-unresolved`) and `contracts/stencils/loom/loom-fragment-plan-ahead.md`: the twin statement in `contracts/specs/loom-plan-spec.md` was left unchanged and now contradicts both.
   - Evidence: `loom-plan-spec.md:275` says "The `Old` side must resolve against the tree before any card runs."
   - A Go member that a snapshot plan creates now passes without resolving against the tree.

2. **LOW** — `internal/planglyph/handle.go`, `renameDeclSource`: the change makes C# members and snapshot `Rename` new sides an explicit refusal, but two untouched comments still promise that every snapshot-created ref passes the resolve pass.
   - `internal/loomshed/gates.go:267` says "A ref a dependency's snapshot plan creates counts as present: it passes path-missing and the glyph resolve pass."
   - A `Rename` of such a C# member, or of a new-side-only symbol, still fails the resolve pass with `rename-old-unresolved`.
   - `internal/loomshed/partcheck.go:105` and `:143` say "counts as present", which carries the same unqualified reading.

3. **LOW** — `loom-fragment-plan-ahead.md`, "You may rename a Go symbol that a snapshot plan creates under a `Create` target.": "under a `Create` target" can be read as saying where the writer puts the rename, not how the snapshot plan creates the symbol.
   - The next sentence forbids only new-side symbols and C# members, so the intended meaning is "a Go symbol that a snapshot plan's `Create` target creates".

4. **LOW** — `renameDeclSource` doc comment: the existing sentence "It reports ok false … when Old did not resolve found" is still unconditional, and the added "One Old side that did not resolve found still derives a declaration" contradicts it instead of qualifying it.

Tool calls (2 of 6):
- A grep for "snapshot plan", "ahead scope" and `rename-old-unresolved` across the repo, because my context did not show the other places that describe them.
- Reads of `loom-rubric-plan-review.md:108-120`, `gates.go:262-270` and `loom-plan-spec.md:272-280`, because only grep lines or nothing from them was in context.
