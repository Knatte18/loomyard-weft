```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. I re-ran each set-premise finding's search and checked that the fix covers every member.

Findings left unchecked: none. F1, F3, F5, F6, F7 and F8 were rerun; F2 has no set premise; F4 is `decision`-class and not fixed.

- **LOW**: The `dispatch` doc at `internal/autonomyengine/module.go:131` is F5's stale twin.
  - Changed text: send's doc at `module.go:150-151` now says "A forward carries the item's run, or its slug when the item's tags name none; an item about no entry ... carries neither".
  - Problem: the `dispatch` doc two functions up still reads "Every forward carries the item's run, or its slug when the item's tags name none, so a run's teardown can drop it."
  - Why it is wrong: `dispatch` calls `send`, and `Item.Slug` is "empty for a line about no run" (`item.go:46`). A notice about no run is therefore dispatched with an empty Run tag, which is the case the fixed `send` doc now names.
  - Suggested change: the same rewording at `module.go:131`.

Covered sets with no finding:
- F3: the only other `"[autonomy] draft-offer "` match is the deliberate assertion at `release_test.go:178`, which checks both line forms. It is not a guard.
- F8: `stopclass/actions.go:44` ("offers it each releasable draft task") is still true. `doc.go:63` and `overview.md:2344` already describe batched offers.
- F1: no other "another offer" wording in contracts, docs or internal.
- F6: the only record sites in `release.go` are the drop and the new batched record.
- F7: `doc.go` and `overview.md` make no claim about parks and the wait that the fix contradicts.

Throwaway repositories created: none.

Tool calls:
1. Grep for the F3 prefix, F5 doc wording, F8 single-draft wording and F1 "another offer" across the repo: my context held only the files the fixer read.
2. Grep for draft-offer wording in `doc.go`, `overview.md` and `orch-role.md`, and for `m.record(` sites: those docs and the other record sites were not in context.
3. Read `doc.go:55-70` and `overview.md:2336-2348`, to check F7's and F8's doc twins: not in context.
