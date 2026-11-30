```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 fix, covering every site where F1's premise (a Rename of a snapshot-created symbol, and the text stating how the gate treats such a symbol) reaches.

**Findings left unchecked:** none. F1 is the only finding.

**LOW:** the doc comments in `internal/loomshed/gates.go:267` and `internal/loomshed/partcheck.go:105` were left as they were.
- **Changed text concerned:** the new exception in `contracts/specs/loom-plan-checks-spec.md` (`rename-old-unresolved`) and in `loom-fragment-plan-ahead.md`.
- **Problem:** `gates.go` still says without qualification that a ref a snapshot plan creates "passes path-missing and the glyph resolve pass", and `partcheck.go` says it "counts as present".
- **Evidence:** `renameDeclSource` still returns blocking `rename-old-unresolved`, from inside the resolve pass, for a Rename whose Old side is a snapshot-created C# member or a symbol the snapshot only renames to.

The other sites my search found need no change for F1:
- `loom-plan-spec.md:277` is about a symbol the same plan creates.
- The `glyph-not-found` spec entry stays true.
- `loom-rubric-plan-review.md:115` is about naming a snapshot symbol, not renaming it.
- `internal/planglyph/doc.go` and `internal/planparser/doc.go` were updated.

Tool calls (1 of 6):
1. One grep over `internal`, `contracts` and `docs` for `rename-old-unresolved`, `plan.Ahead`/`AheadScope`, "snapshot plan" and "plan-ahead record", because my context did not show which other sites state or apply the exemption.
