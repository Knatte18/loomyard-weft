no findings

Cases I built against the F1 and F2 proposals, none of which broke anything:
- A Rename inside one directory counts as written, so the directory is kept, as it should be.
- A member Delete in a package that still holds Go files is kept, because the directory holds a `.go` file.
- Under a non-Go plan, a directory with no `.go` files was already dropped.
- No `Uses` group type exists among the card type constants, so `writtenRefs` has no read-only group to count as a write.

Not a finding: when one card of a batch creates a file and a later card deletes it, `writtenTo` keeps the directory even if it is gone. The old code behaved the same way, so the fix did not make it worse.

No throwaway repository created.

Tool calls:
1. grep of the `CardType` constants in `internal/planparser`, to check whether a `Uses` group type exists that `writtenRefs` would count as a write. My context did not show `plan.go`.
