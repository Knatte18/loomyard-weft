```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings.

1. **MEDIUM**: `docs/overview.md:495` was not updated for F6.
   - The line, added by this branch, reads: "A released task's Queue cell numbers it in start order only when no dependency holds it, and otherwise names what does."
   - `startOrder` in `internal/boardengine/render.go` now also withholds the number from a task with no dependency while its parent's open front task is running or held.
   - The twins in `internal/boardengine/doc.go` and `_lym/landing/summary.md` were updated; this one was not.

2. **LOW**: `internal/boardengine/render.go` now judges one dependency two ways in the same table row (F2).
   - `startOrder` uses `b.dependencies.Pending`, which counts a slug the board no longer holds as met.
   - `afterCell` still uses `unmetDependencies`, whose comment says "A dependency the board holds no entry for counts as unmet".
   - So a task whose dependency was pruned shows that slug under After and also a start number under Queue.
   - The boardIntro line in the same files says "An entry waits only on the open entries it names under After". The After behaviour predates the fix, but the number beside it is new.

3. **LOW**: two doc comments in `internal/configcli` do not mention the re-render F8 added.
   - The comment on `runReconcile` (`configcli.go`) and the one on `reconcileDefaultLayer` (`hubwide.go`) list what an apply does (write, commit, push, report) and say nothing about the board re-render.
   - `runConfig`'s comment and `configcli/doc.go` both state it.

Tool calls:
- One Bash call: the branch diff of `docs/overview.md`, lines 150-172 of `boardengine/doc.go`, and a grep for other statements of the queue, re-render and beam-read behaviour. My context did not hold the overview text, that `doc.go` span or the wider matches.
