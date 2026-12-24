```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the fix's code changes for correctness, tracing inputs through `settleActions`, `judge`, `checkActionLocks`, `replayedOwnWaits`, the `isFiling` pass-through in `board.go` and `checkActionFields`.

1. **LOW**: `replayedOwnWaits` and its use in `changeEntry` can let a replay strip a locked action's wait on an entry that stays on the board.
   - **Input:** origin holds a done or running action `a` waiting on done `t`. The commit removes `t` and strips it from `a`. Origin has meanwhile changed `t`, or added another entry that waits on `t`.
   - **Trace:** the commit-side set accepts `t`, so `changeEntry` applies the strip. `removeEntry` then reports the removal of `t` lost or refused, and `t` stays.
   - **Result:** `a` has lost a wait that no removal justified, although `doc.go` says the locks hold in the replay. Before the fix this change was refused. Other entries already behave this way on a lost removal.

2. **LOW**: the new `doc.go` sentence "So does the move a raddle filing makes of a wait onto the filed parts" holds for the direct write only.
   - **Input:** a filing commit that moves running action `a`'s wait from the run entry onto the parts is replayed after a rejected push.
   - **Trace:** the run entry is not removed, so `replayedOwnWaits` accepts neither it nor the parts (no removed id). `checkActionLocks` refuses `a`'s change, while the parts and the raddle store land.
   - **Result:** `a` still waits on the run entry. The sentence needs to say this applies to the direct write, or the replay needs to recognize the move.

I found nothing wrong in the F2, F3 or F7 changes. Every `checkRunLocks` and `settleActions` caller matches the new signature. All four new rows are shown failing with their code broken.

No tool calls made; no throwaway repositories created.
