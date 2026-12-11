```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state and ran its failure and restart paths. I made no further tool calls.

**Findings**

1. **MEDIUM, D2 (its failure path) with the batten driver:** a failed copy is never retried.
   - D2 says a failed copy only warns, leaves the mark unset, "and a resume tries again".
   - But `Land` carries on to Done after the warning, so the run never resumes `Land`. It goes on to `Worktree-Teardown`, which deletes the task worktree.
   - The retry D2 promises therefore never happens: the hub loses that run's notes and nothing signals it. They stay only in the records archive, which nothing reflects.
   - The acceptance bullet ("a failed copy leaves … the mark unset") pins the dead state, not a retry.
   - Fix: either retry the copy inside `Land` within a bound, or state plainly that a failed hand-off drops the run from reflection, and drop the "a resume tries again" claim.

2. **MEDIUM, D2 with D4 (writer and deleter of the same subdirectory):** `Land` writes into the directory without taking its lock.
   - D4 deletes covered notes and "each run subdirectory left empty" while holding the hub friction directory's lock. D2's copy takes no lock.
   - A `<slug>/` directory can be left empty while a later run of the same slug copies into it. That happens on a re-run after a cancel, or after a lost mark.
   - In that case the settle can remove the directory between `Land`'s mkdir or temp write and its rename. The rename fails and becomes finding 1's silent loss.
   - Whether a subdirectory holding only a temp file counts as "empty" is not defined.
   - Fix: have D2's copy take the directory's lock (waiting is fine, because the dobby holds it only for one tick's step), or have the settle remove a subdirectory only when it has no entries at all.

3. **LOW, D1 with D2 (old-shape runs):** an interrupted old reflection can be filed twice.
   - Take an old-binary reflection that was killed (not live) after it filed issues but before writing its report. It leaves `reflection-covered.json` and the live notes behind.
   - The new stub never settles that record. D2 then copies the same notes, and they are filed again.
   - The open risk covers only a still-live agent. Fix: widen the risk line to an interrupted old reflection.

4. **LOW, D6 with the resume path:** a resume at `Close-Window` reopens the window.
   - D6 stops the reopen only once `Close-Window` is in the run's history.
   - A resume whose current row is `Close-Window` itself still passes `pastOpenWindow`, so it reopens the window and the row then closes it at once.
   - A batten run from before the deploy, resumed at `Land`, has no `Close-Window` in its history. It reopens the window, which then stands until teardown.
   - Fix: also stop the reopen when the current row is `Close-Window` or a later row.

5. **LOW, D4 with D5 and today's `frictionengine` spec:** the reflection spec's run-specific fields have no source in the dobby.
   - `frictionengine`'s spec and its deps validation need `ParentName`, `RowName` (Friction-Reflect) and `TaskSlug`, and the stencil fills `parent_directive`.
   - D4 says "posts nothing to the orch" and D5 drops the single task slug, but neither says what parent the dobby-started agent's directive names, or what replaces those fields.
   - Fix: say the parent directive names the nearest live orch, as the board tidy's does, or none, and that the single-run fields go.

**Pairs checked**

| Pair | Result |
|---|---|
| D1 with D2 (live notes and archive siblings of old-shape runs) | broken, LOW (finding 3) |
| D1 with D4 (the stub's `friction: skipped` against the dobby doing the reflecting) | held |
| D1 with the constraint on `PATTERN-run-records` (delete only after cover, records copy kept) | held |
| D2 with D3 (copy into a machine-local `.lym` directory; notes stay in the records, so it is a cache) | held |
| D2 with D4 (writer and deleter of one subdirectory, no shared lock) | broken, MEDIUM (finding 2) |
| D2 failure path with batten's Done flow | broken, MEDIUM (finding 1) |
| D2 with D4 (pair model against dobby model) | held, stated in the open risks |
| D2 with D6 (ordering: `Close-Window` comes before `Land`; the copy needs the worktree, not the session) | held |
| D2's land lock with D4's directory lock (no nesting in either direction, so no deadlock) | held |
| D3 with D4 (one in flight per machine through the try-lock; any dobby settles from the record) | held |
| D4 timeout with D2's double-hand-off bound (re-filing acknowledged in both) | held |
| D4 with D5 (spec fields and parent directive) | gap, LOW (finding 5) |
| D6 with `reopenWindow` and resume | broken edge, LOW (finding 4) |
| D6 with teardown's EndSession (detach, then end the session) | held |
| D6 with D7 (slot unchanged; overlap bounded by one batten pass) | held |

Every acceptance criterion and constraint matches the decisions it touches, except the D2 failure bullet, which falls under finding 1.

I made no tool calls.
