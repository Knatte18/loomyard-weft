```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: check that each finding's fix covers its whole set.

- **F1 (boardengine `doc.go` dobby sentence):** one site. The removed sentence has no twin in the repo; `internal/dobbyengine/doc.go` carries the dobby side.
- **F2 (candidates loop):** `startReady` is the only place that walks `fastLaneFirst`'s duplicated list. The `tried` map covers it.
- **F3 (board skill):** `plugins/ly/skills/board/SKILL.md` lines 31, 175 and 199 are the only queue-order statements outside `docs/overview.md`. Line 199 and the `project` bullet are both updated. `docs/overview.md:903` already says the lane goes ahead of the queue.
- **F4 (dry notice no longer waits for a run):**
  - The "no run going" dry sentences are all updated in `starts.go` (doc comment and notice text), `dobbyengine/doc.go:112` and `docs/overview.md:904`.
  - The remaining "no run going" mentions at `starts.go:111` and `:181` and `dobbyengine/doc.go:108` concern start order, not the dry notice, so they stay correct.
  - `state.go:64`, `loop.go:433` and the `starts.go` header comment make no run claim.
  - No other file mentions fast lanes or the dry notice: the `fast-lane`, `lane: fast` and `LaneFast` grep lists only the files above.

No throwaway repository created.

Calls:
1. grep for the "no run going", dry-notice and `DryLanes` wording, and the queue-order wording in the docs: to find sibling statements the fix might have left stale.
2. grep -l for the fast-lane identifiers over the repo: to confirm the full set of files touching the lane.
3. grep in `loop.go` and `state.go` for lane and dry mentions: they were not in my context.
