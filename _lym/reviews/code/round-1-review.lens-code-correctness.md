```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each function and branch the diff changes on concrete inputs. I found nothing to report.

**Cases run:**

1. **`watchStop`, child `done`, batten `running` at Run-Shed, derived `landing`.** `WaitDied` is false and the derived state is outside the stop set. `childStopped` is false and batten is running, so this is no stop. Correct: no line while landing (`runwatch.go:285-295`).
2. **`watchStop`, child `done`, batten `blocked` at Land, derived `landing`.** `BattenState` is not running, so this is a stop. Correct: a failed Land or Worktree-Teardown row still owes its line.
3. **`watchStop`, child `done`, batten `done`, derived `landed`.** The switch returns true, so the landed line is owed once. Correct.
4. **`watchStop`, child `done`, batten `running` at Worktree-Teardown.** This is no stop. Correct.
5. **`watchStop`, `ChildRead` false with an empty `ChildState`, batten running.** `childStopped` is false, so this is no stop. Unchanged from the base and correct.
6. **`watchStop`, child `awaiting` or `failed` or `blocked`, and child `cancelled`.** Each is still a stop. Correct: the change narrows only `done`.
7. **`watchStop`, `WaitDied` true over a done child.** This is a stop. Correct.
8. **Dedup at `runwatch.go:208`, stop at Land, then a retry, then a second stop.**
   - Batten blocked at Land over a done child is told, with Episode = batten history.
   - The retry reads batten running, which is no stop, and `Last` updates.
   - The second block reads blocked again with a longer history, so the reading differs from `Last` and the line is told. Correct: nothing is swallowed.
   - A block with the same history straight after the running reading would also be told, because the dedup compares the five fields against `Last`. A running reading always sits between two blocks, and each block adds a history entry, so this case has no real path.
9. **Dedup, pause lifting over a done child.**
   - Derived `paused` is told.
   - After the lift the reading is derived `landing`, batten running, child done. That is no stop, so no line, where the base told the `done` line again. This is what the board entry asks for.
10. **Dedup across a daemon restart.** `Last` persists in the state record, so the restart test's behaviour carries over to done-child readings unchanged. Correct.
11. **Landed after a done-child reading with `LandNotice` on.** The suppression at `runwatch.go:214` still applies. Correct.
12. **A batten that wedges at Land, neither failing nor advancing, over a done child.**
    - The watch is now silent.
    - `noticeCondition` gives no `[dobby notice]` for a child that is not running (`runnotice.go:258`).
    - The base's `done` line was a one-time finish report, not a stall alarm, so no stall coverage is lost. No finding.
13. **`childStateDone` constant (`runnotice.go:43-44`).** It equals the shed's `done` state string, the one `writeChild("done", …)` writes in the tests. Correct.

**Findings:** none.

**Tool calls:**
- `sed -n 240,275p internal/dobbyengine/runnotice.go`: read `noticeCondition`'s guard on a done child for case 12. My context held only grep hits for that file, not the function body.
