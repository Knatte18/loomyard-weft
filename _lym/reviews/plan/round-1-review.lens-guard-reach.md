```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: whether each guard, refusal or branch a card adds can be reached, and whether any guarded site recurs unguarded.

**Per guard, reachable or not**

- **Card 2: the tick record stands for "the program has read" (used by card 5's step 6).** Reachable and sound. `Store.Read` writes `eventRead{By: sender}` on a program's first read even when its mailbox is empty (verbs.go:474-475), and `applyRead` sets `programs[By]` (fold.go:673). So an empty first `Tick` makes the program a receiver.
- **Card 3: `storePost` keeps `Fallback` only for a strand fallback and a program receiver.** Reachable from both of card 6's posting paths.
- **Card 3: `isOpenQuestion` widened to a program holder with a `Fallback`.** Reachable. It also reaches `releaseGoneHolder`'s asker-gone settle through `isOpenQuestionOfThisHub` (sweep.go:274), as the card says.
- **Card 3: the four `SettleUnanswered` refusals.** All reachable: a strand client over the socket, an unknown id, an id another program holds, and a second settle.
- **Card 3: the new reason `holder-settled` reaching `noticeUnansweredLocked`.** Reached, but the reason branch there is not updated (see finding 3).
- **Card 4: `MarkHeld` refuses a strand sender; it skips an id the sender does not hold.** Both reachable; a post that fell back is an id no longer held.
- **Card 4: the `fallBackLocked` candidate test (unread, or an open question, with no recent mark).** Reachable. After a move, the program sits on `Path`. If the orch strand later goes, `releaseGoneHolder` finds `!isStrandName(next)`, journals the post undelivered and does not loop back to the program (sweep.go:249-258). No recurrence.
- **Card 4: a zero `FallbackAfter` moves nothing.** Reachable in tests; production sets it through `daemonOptions`.
- **Card 5: steps 1, 2, 3, 4 and 6.** All reachable through the hubforge rows card 5 lists.
- **Card 5: step 5, dobby liveness.** Reachable. The probe's `TryAcquireWriteLock` does not make a starting dobby give up, since the dobby takes its lock with `AcquireWriteLockWithin` (dobbyengine/loop.go:343).
- **Card 5: a failed read of the level, the dobby lock or the tick record.** Reachable.
- **Card 5: a failed `PrimeName`, `ReadOriginFor`, `ParentOf` or `DobbyGeometry`.** Reachable, and the card does not say what the rule answers then (see finding 1).
- **Card 6: `postNotice` and `PostAsProgram` apply the rule only when `tags.Run` is set; `--parent` takes the run from the strand slug.** Reachable. An empty run, a beam's name or the prime's name each stays with the orch.
- **Card 6: `--parent` refused while no strand is recorded.** Reachable as today, since step 1 leaves an unrecorded orch unchanged.
- **Card 9: `Hand` at `none` calls `Direct`; at `lym` it returns `ErrNoOrchStrand` when the orch records no strand.** Both reachable.
- **Card 9: a chase line naming a forwarded original adds no item.** Reachable. The knock-off lists the original through the widened `OpenQuestions`. The module's own forward is never listed, because `isOpenQuestionOfThisHub` requires a strand sender.
- **Card 9, `Tick` step 1: a `CREEL` notice.** Reachable, since `noticeUnansweredLocked` notifies a program that has read. Its "run step 2 this tick" adds nothing (see finding 4).
- **Card 9, `Tick` step 1: a reply to a forward in the record; a reply whose entry is gone; any other message.** All reachable.
- **Card 9, step 2: drop on `asker-gone`, on a run no longer listed, or on a move to the orch.** All reachable.
- **Card 9, `relay`: drop when creel refuses the reply because the original is settled, its asker is gone, or the module no longer holds it.** Mostly unreachable (see finding 2).
- **Card 10: run-watch closure maps `ErrNoOrchStrand` to `(false, nil)`; triage closure refuses while its own orch is not live.** Both reachable.

**Findings**

1. **MEDIUM — design — `_lym/plan/05-orchroute-run-post-rule.md`, `RunPostReceiver` Intent.** The card says what happens when the level, the dobby lock or the tick record fails to read, but not when `fabricengine.PrimeName`, `ReadOriginFor`, `hubgeom.ParentOf` or `hubgeom.DobbyGeometry` fails. Its signature returns `error`, and card 6 calls it on every tagged notice and every `--parent` post. A post that succeeds today could then fail on a bad origin record or a board read.
   - Evidence: `ParentOf` returns errors from `ReadOriginFor`, `boardengine.ReadTasks` and `fabricengine.List` (hubgeom/parentof.go:42-60). `DobbyGeometry` errors on a worktree with no directory, such as a beam absent on this machine (hubgeom/dobbygeom.go:32-36). D3's Bound requires that a broken module never blocks a run's post.
   - Fix: state that each of these failures answers `orch` unchanged and logs, never an error.

2. **MEDIUM — consistency — `_lym/plan/09-autonomy-module.md`, `relay`.** The drop branch "when creel refuses the reply because the original is settled, its asker is gone or the module no longer holds it" mostly cannot occur. `ReplyWith` refuses only an id no longer in the pool, or a caller that neither holds nor has read the message. It has no refusal for an original already settled or replied, and the module has always read the original, even after card 4 moves it.
   - Consequence: suppose the orch answers a forward in the same tick that creel moved the original. Step 1 relays before step 2 detects the move, so the reply is accepted and the asker can get the orch's answer twice.
   - Evidence: verbs.go:341-356, the only refusals in `ReplyWith`.
   - Fix: have `relay` check the original's state itself (held by the module, still open) before replying, and stop resting the drop on a creel refusal.

3. **LOW — consistency — `_lym/plan/03-creel-program-held-questions.md`, `Store.SettleUnanswered`.** It settles through `settleUnansweredLocked` with `holder-settled`. That function's `noticeUnansweredLocked` special-cases only `UnansweredHolderGone`. So the asker's notice reads "was read and chased 0 times with no reply", which is false for a module settle. Card 3 does not list `noticeUnansweredLocked`.
   - Evidence: creelengine/chase.go, the `why` switch in `noticeUnansweredLocked`.
   - Fix: add `creelengine#Store.noticeUnansweredLocked` to card 3's Edit list with a why-text for the new reason.

4. **NIT — design — `_lym/plan/09-autonomy-module.md`, `Tick` step 1, `CREEL` notice branch.** "Runs step 2 this tick" is a no-op, because step 2 runs on every tick regardless. The branch's guarded behaviour never differs from the plain path.
   - Evidence: card 9's `Tick` order, steps 1 and 2.
   - Fix: say the notice is logged and adds no item, and drop the step-2 trigger.

Tool calls:
1. One Bash call over `internal/creelengine` and `internal/dobbyengine`. It read where programs become receivers (verbs.go:474, fold.go:661-673), `ReplyWith`'s refusal lines, the `releaseGoneHolder` body, and the dobby's lock acquisition. The manifest had none of `Store.Read`'s empty-read path, `ReplyWith`'s refusals, `releaseGoneHolder`'s body or the dobby's own lock call.

No throwaway repositories created.
