```yaml
lens: guard-reach
outcome: reported
```

Lens: guard-reach. I traced each guard, refusal and branch the cards add, from a real entry point.

**Findings**

1. **MEDIUM. Card 11, D15's switch between modes.** The "end once no action is in flight" guard has a gap: a new action can start after the wait ends, and that path is left unguarded.
   - `awaitActionsAndEnd` polls `State.Actions` from `lym view open`, then sends SIGTERM. Nothing on the server marks it closing between that poll and the signal. A click in that window starts an action, under `lifecycle.begin` or `runAction`, that the SIGTERM then cuts.
   - D15 says the switch ends the server "once no action is in flight as D1's re-exec waits". D1's wait is the closing mark taken under the server lock (card 7, `lifecycle.check`), not a poll from outside.
   - Card 7 keeps `watchServer`'s `ctx.Done()` branch as it is: today `internal/hubview/run.go:282-283` returns `exitStopped` at once. So the stop path ignores every action in flight. The goroutine waiting on a D9 child dies with the server: the child's record is never removed, its kept outcome is lost, and an in-process autonomy write is cut off.
   - Fix: route the stop through the hold. SIGTERM or `ctx.Done` marks the server closing under the lifecycle lock, and the server exits once no action is in flight. Open's poll then only waits for the lock to free.

2. **LOW. Card 7, `Server.serveEnd`.** No guard is stated for an end posted with an item key that has no flight, or whose flight already ended.
   - The input that reaches it: a stale page posting the end action after the child ended, which the 5-second refresh makes likely.
   - With no stated branch, the route's answer is undefined. `runproc.EndRecord` on a removed record is harmless.
   - The card should name the 422 or no-op answer and its input.

3. **LOW. Cards 10 and 7, the order of `checkAction`'s refusals.** For `resume` and `pr-continue` on a run another machine owns, card 7's `WorktreeOf` refusal usually fires first, because no task worktree of such a run stands here. Card 10's owner refusal then never shows for those two actions; it is reached only for `cancel`, `decision` and `answer`.
   - Card 10 says the refusal uses the same text as the tooltip, but does not place it before the worktree check.
   - Fix: run the owner check ahead of the worktree check.

Tool calls:
- I listed the funcs in `internal/selfexec` and `internal/lymtemp` to confirm that card 7's `Replaced` seam and `lymtemp.CreateTemp` exist. My context had neither package's API.
