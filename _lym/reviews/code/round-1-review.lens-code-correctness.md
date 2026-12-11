```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each branch and error path the diff adds or changes with one concrete input.

**Branches run**

1. `loop.go:930-934` `tick` → `tidyStep` error. Case: a tidy report exists and `Notice` returns "no orch strand is recorded". `settleTidy` returns its error before `stopTidyStrand` and before `UpdateState`, so `Tidy` stays in the record. `tick` goes on to intake, `landBeams`, `Deps.Tick` and `owesAll = false`, and the next tick posts the report again. **Correct.**
2. `tidy.go:382-386` deadline path, `Notice` failing. The strand is stopped first, then the post fails and `Tidy` stays. On the next tick there is no report, so `agentDeadline` runs again and is still past, `stopTidyStrand` runs again, and the no-report line is posted again. The second `StopStrand` on a stopped strand can log one Warn per tick. The old code ran the same calls each tick before it aborted, so this is not new. **Correct.**
3. `tidy.go:369-377`: the notice succeeds, then `UpdateState` fails. The error is now logged instead of aborting the tick, and the next tick posts the report a second time. The old code did the same, so this is not new. **Correct.**
4. `tidyStep` → `spawnTidy` with `NearestOrch` failing. It is now retried each tick and logged once per episode, and no later step relied on it. **Correct.**
5. `land.go:112` review-wait guard, `step = {ParentElsewhere}` and the reading awaits review. `ReviewWait` is false, and `!Refused && !ParentElsewhere` is false because `&&` binds tighter than `||`. The review notice is posted once and `ReviewWait` is recorded. **Correct.**
6. `land.go:126,130-134` with `step` nil, an owner and a pass. The notice is posted and `ParentElsewhere` recorded; if `Notice` fails, nothing is recorded and the next tick retries. With `step = {ParentElsewhere}` and the owner still there, it returns nil and nothing is posted twice. **Correct.**
7. `land.go:136-143` with `step = {ParentElsewhere}` and a pass with no owner. When `Land` succeeds, the step is recorded closed. When `Land` fails, `step.Refused` is false, so the refusal notice is posted and `Refused` recorded. **Correct.**
8. `land.go:117-124` with `step = {ParentElsewhere}` and a reading that does not pass. The step is cleared. **Correct.**
9. Alternations: refused → owner → no owner and refused, and review wait → owner. Each transition posts one notice and overwrites the step's flag. Nothing outside `land.go` reads `LandState`; my grep found no other reader. **Correct.**
10. Restart. `parent_elsewhere` round-trips through `state.go:114`. A step recorded by a binary from before the fix stays closed, because it is indistinguishable from a landing that was asked. See finding 1. **Limitation.**
11. `runwatch.go:217` `watchRun`: `Before: last`. `last` is the pointer from before the reassignment, so `Before` holds the earlier reading or nil. **Correct.**
12. `runwatch.go:384-386` drop with `len(owed)==1` and `Before == nil`, a first reading. `Last` becomes nil and the status times are cleared. On the next tick `readWatchedRun` sees `Last == nil`, reads the child and owes the stop again with no `NextTry`, so it posts at once. **Correct.**
13. Same drop with `Before` holding an earlier running reading. Clearing `StatusSeen` and `ChildSeen` makes `written` true, so the child is read again, the stop is seen and the line is owed again.
    - If the child read fails, the child part stays at the older running value, so the stop does not show. `StatusSeen` stays zero, so the following tick reads again.
    - If the child was written after the listing (`ok` false), the memory is left as it was and the next tick retries.

    **Correct.**
14. Same drop on a dead-driver line. The remembered reading carries `WaitDied` without the told `ChildError`; `compared()` ignores `ChildError` anyway. The restored `Before` differs in `WaitDied` or in the stop fields, otherwise no line would have been owed (`runwatch.go:191,202`). So the stop is owed again. **Correct.**
15. Other memory `watchRun` changes along with `Last`: `Level` is unaffected, and `StatusSeen`/`ChildSeen` are cleared. The arbiter-hold path returns `unread`, so no line is owed and `Before` is not involved. **Correct.**
16. Lines `[A, B]` owed, and A is dropped after 3 failures. Because `len==2`, there is no restore: `Last` belongs to B, B posts later, and nothing is posted twice. If B is later dropped with `len==1`, `Last` returns to B's `Before`, which is A's reading, and a stop B that still stands is owed again. **Correct.**
17. A single owed stop A, with `Last` moved on to a reading that owed nothing. The drop overwrites `Last` with A's `Before`. On the next tick the current reading is owed if it is a stop, or at rows level. The orch never heard A, so this is acceptable. **Correct.**
18. Records from before the fix: an owed line has no `before`, so `Before` is nil. A drop sets `Last` to nil and the next tick re-reads; at rows level that owes one line for the current reading. **Acceptable.**
19. `runwatch.go:369-372` age drop, with no orch for an hour of awake time. Posts that find no orch count no attempts, so the line hits `watchLineMaxAge` and is dropped with no restore. `Last` keeps the stop, which is never owed again. See finding 2. **Same fault class left on this path.**
20. Tests: each would fail without its fix.
    - The tidy subtest: `tick` returned the error and the hook never ran.
    - The land subtest: the closed step meant no land.
    - The run-watch row: no repost without the restore.

    The run-watch row only exercises `Before == nil`, so the status-time clearing in case 13 has no test. See finding 3.

**Findings**

1. **LOW · design** · `internal/dobbyengine/land.go:126`. A beam stuck before this fix stays stuck after the upgrade. Its record holds a closed empty `LandState` from the old owner notice, which `land.go:126` still treats as closed. The fix does not clear such a step; it cannot be told apart from a landing that was asked, so recovery still needs the ready flag to drop. Evidence: `land.go:126`, `state.go:110-115`.
2. **LOW · design** · `internal/dobbyengine/runwatch.go:369-372`. A newest line dropped at `watchLineMaxAge` keeps the stop as `watch.Last`, so a stop that still stands is hidden for good. This is the same fault as the three-failures drop, reached when no orch is recorded for an hour of awake time, because a post that finds no orch counts no attempt (`runwatch.go:391-392`). The summary declares it on purpose ("A line dropped after an hour of awake time still leaves its reading in place"). Whether it is in scope is the handler's call. Evidence: `runwatch.go:369-372`, `_lym/landing/summary.md:40`.
3. **LOW · design** · `internal/dobbyengine/runwatch_test.go:683-702`. The run-watch row only covers a dropped first reading (`Before == nil`). Clearing `StatusSeen`/`ChildSeen` at `runwatch.go:385` is what makes a child-side stop with a non-nil `Before` visible again, and no test would catch its removal: without it the child part is taken from the older running reading and the stop stays hidden. Evidence: `runwatch.go:236-238,385`, `runwatch_test.go:686-701`.

Tool calls:
1. `grep` for `agentDeadline` and the `StopStrand` wiring in `tidy.go` and `beamcli`, to settle whether the deadline-path retry re-stops a strand already stopped. The manifest held neither definition.

I created no throwaway repositories.
