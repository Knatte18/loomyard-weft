```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. I tried to break the review's proposals that the fix carried out.

Proposals challenged: F11 (run the existing merge flows, confine only the runners that follow HEAD), F12 (keep the push, refuse on origin-only commits, declare a PATTERN change), F13 (`read_only` pins, refuse every operation in the prime), F14 (`--git-dir=<common dir>` for unconfined ref updates), F15 (`lym-host` under the state dir, plus a `PATTERN-lym-files` exception).

1. MEDIUM. F12, the D10 bound ("its push is the one GitHub write a tent can cause") and the new `PATTERN-tent-exits` Constraints bullet.
   - The claim is too broad. The hub's background pusher already pushes the commits a tented session makes, and after this change it pushes the brokered ones too.
   - Evidence: the prompt this session runs under says "A failed push needs no action from you, since lym pushes your commits later". D7 also reasons about "The background pusher can advance the floor" for the caller's branch.
   - What makes `webster-reset`'s push different is that it is synchronous, made on the tent's request, and can rewind origin. The pusher's later forward push also happens because of a tent.
   - The bound and the Constraints bullet should name what sets this push apart: the one push a tent requests that rewinds origin. The PATTERN rule text "no GitHub write but the host's `webster-reset` push" reads fine on its own.

2. LOW. F14, D7: "Every unconfined ref update … runs with the common dir as git dir …, so … git writes no reflog in the caller's admin dir".
   - Concrete case: the agent runs `git reset --hard` to an older own commit, then runs `git reset --hard HEAD@{1}` to undo it (a common habit).
   - The worktree's `logs/HEAD` never received the brokered entries, so `HEAD@{1}` names whatever entry was there before.
   - D6 allows a ref-moving reset to any ancestor of the tip above the floor, so the "undo" can rewind further and drop unpushed commits. They can still be recovered from the branch's reflog in the common dir.
   - The change also stops `git reflog` in the worktree from showing brokered commits and resets. D7 or D4's bound should state this, and name `<branch>@{n}` or `git reflog <branch>` as the working form.

3. LOW. F15, D7: "The per-stage directories sit there rather than under `lymtemp`".
   - Moving them out of `lymtemp` loses `Root.Sweep` (see `PATTERN-lym-files`, Temp root: "`Root.Sweep` removes the run directories of dead owners").
   - If the daemon is killed mid-stage, its stage directory and index copy stay under `lym-host` for good.
   - D7 names no removal of a dead stage's directory, and the new `PATTERN-lym-files` exception does not say who cleans it.

I found no failing case for F11's flow reuse or F13's pins beyond the bounds the fix already states.

Tool calls made: none. Throwaway repositories created: none.
