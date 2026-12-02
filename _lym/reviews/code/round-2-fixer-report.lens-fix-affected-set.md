```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's fix covers every site of the nil-modes `buildView` set.

Findings:

1. **MEDIUM** — `internal/boardengine/expect.go:61`, unchanged by the fix. `buildView(..., b.now(), nil)` still passes nil modes, the same defect F1 names for `Board.View`.
   - The review names only `board.go:428`.
   - The `buildView` call sites are `render.go:148` (modes passed), `board.go:430` (now passes modes) and `expect.go:61` (still nil).
   - I did not read what `expect.go:61` does with the view, so I can't say whether a user-visible page shows the account there.
   - If that view reaches the live page or a write response, it still shows the entry's own account.
   - If it only checks write expectations, the nil may be fine.

2. **LOW** — `internal/boardengine/view.go:89` and `:126` are not shown to have been updated.
   - View.go:89 says the account is "the entry's own account field when the projection was built with no settings read".
   - View.go:126 says "nil leaves each its own account field".
   - Both stay accurate for the nil case, so there is no contradiction.
   - Neither mentions that `Board.View` now supplies modes.

3. **LOW** — `internal/hubgeom/beammodes.go:203` is a warning that says "the board files show each entry's own account".
   - It now also holds for the live page whenever the read fails.
   - It stays accurate, so this is only a note.

The remaining sweep for "served live", "serves live" and "no settings read" found no other stale statements. The two removed sentences were the only ones.

Throwaway repositories created: none.

Calls:
1. `grep buildView(` plus the stale-phrase search, one combined Bash call: my context lacked the full call-site set of `buildView` and any other doc text saying the live page shows the entry's own account.
