```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge F1's proposal (derive the rename from the snapshot's declaration head) with a concrete failing case. I built one.

**MEDIUM** (arguably BLOCKING): the proposal assumes a snapshot plan still holds its declaration heads, but a dependency that has started executing has lost them for every bound card.

- **Changed text:**
  - `AheadCreates` filling `Declarations` from `c.Declarations` (`internal/planparser/ahead.go`).
  - The `renameDeclSource` ahead branch and its detail string (`internal/planglyph/handle.go`).
  - `contracts/stencils/loom/loom-fragment-plan-ahead.md`: "You may rename a Go symbol that a snapshot plan creates under a `Create` target."
  - The new `rename-old-unresolved` sentences in `loom-plan-checks-spec.md`.
- **Case:** dependency D's plan is approved and Webster has recorded the batch that creates `sub#Gadget`, but D has not landed.
  1. `internal/runplan/postbatch.go:389` runs `BindHandles`, which rewrites D's plan on disk.
  2. `rewriteBulletLine` (`internal/planparser/rewrite.go`) collapses `` `plan:sub#Gadget` -> `func Gadget()` `` into `` `sub#Gadget` ``. Its comment says "A Create declaration bullet … collapses once its handle binds to a glyph."
  3. `takeSnapshots` and `writeSnapshot` (`internal/loomshed/aheadcheck.go`) copy that plan as the records branch holds it, and require only that it is approved.
- **Result:**
  - `AheadCreates` still lists `sub#Gadget` in `Refs`, because it is a Create target. `c.Declarations` is empty for it, so `DeclarationOf` returns false.
  - A Go rename of it is then refused with `rename-old-unresolved`. The detail blames "a C# member, or a symbol that plan only renames to", and neither is true here.
  - The stencil tells the writer this rename is allowed, because the symbol is under a `Create` target. This is F1's original complaint again, for a dependency that is mid-execution.
- **Tests:** the new `TestValidatePlan_AheadMemberGlyph` rows seed only an unbound `plan:` handle, so they don't reach this case.
- **Not verified:** I did not run this case. It rests on reading the code above, and on the records branch carrying the rewritten `_lym/plan`.
- **Possible directions:** state the bound-card case in the detail, spec and stencil as "renamed only after the merge". The alternative is to get the head from somewhere that survives binding.

No other findings against the proposal.

Tool calls (all Bash reads):
1. Declaration parsing in `parse.go` and the `BindHandles` callers: neither was in my context.
2. The names of the snapshot functions: how snapshots are taken was not in my context.
3. `splitHandleDeclaration` and `takeSnapshots`/`writeSnapshot`: I needed to see what a snapshot copies.
4. `rewriteBulletLine`: I needed to see what binding does to a Create bullet.
