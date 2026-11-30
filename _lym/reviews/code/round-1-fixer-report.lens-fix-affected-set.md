```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the set searches behind the fixed findings.

**Unchecked findings:** none among those the fixer owns and whose premise is a set (F2, F3/F10, F4, F7, F13). F1, F6, F8, F11, F12 and F14 each name a single site, so I ran no search for them. F5 and F9 are decision-class and out of scope.

**Findings:**

1. **LOW:** `internal/dobbyengine/doc.go:113`, a twin of the F13 `NoSlot` doc fix.
   - The slot rule still says "NoSlot marks a pawl run whose landing hold does not stand, while it only waits on its members."
   - The rewritten field doc at `passes.go:90-91` says `NoSlot` also marks a parked run with a dependency pending.
   - `doc.go:115` ("A parked run with a dependency pending carries NoSlot") states the second case, so the two do not contradict outright. Line 113 still reads as the whole definition, which is the staleness F13 raised.

Nothing else was missed:
- **F2:** no `logger.Warn` or `logger.Error` is left in `parked.go`. No episode set is persisted through `Ticks`/`Restore` in `dobbyengine`, so `parkCapNotices` has no registration site to miss.
- **F3/F10:** the places that list the session-down cases are `skip.go`, `pairteardown/doc.go`, `reedcli/up.go` and `reedcli/doc.go`, and all are updated.
- **F4:** the close guard's conditions in `parked.go`, `dobbyengine/doc.go` and the change description agree.
- **F7:** each branch the finding names has a row.

Tool calls (4 of 6):
1. Grep for episode-set uses in `dobbyengine`: my context did not show whether sets are persisted or registered elsewhere.
2. Grep for docs listing the `reed down` cases: my context held only the files the review named.
3. Grep for `NoSlot` and slot-rule text: my context held only slices of those docs.
4. Grep for remaining warns and park-mark callers, plus `summary.md` lines 28-34: my context did not show the callers across packages.
