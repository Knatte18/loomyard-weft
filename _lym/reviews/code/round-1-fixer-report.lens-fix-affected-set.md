```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fixer's change set (read-only).

Findings I left unchecked: F2, F3, F4, F9, F10, F16. I judged their premises to be single sites rather than sets and reran no search for them. F7 is decision-class and not the fixer's. F8 and F14 are also single sites.

1. **MEDIUM**: `contracts/stencils/autonomy/autonomy-kind-triage.md` (F12), "A note that needs a Discussion becomes a draft motif task of its own".
   - It contradicts `contracts/orchrole/role-triage.md:68-69`: "Never make a motif task, a project or a raddle split from a triage line".
   - The orch handling a handed-on line gets both texts. The same role file allows `motif` at its lines 36 and 48.
   - Lines 68-69 need to exempt a line stamped `full`.

2. **MEDIUM**: the F1 fix in `held.go#holdHeldRound`. A failed or refused hold now sends the item with its row's instruction so the orch can act.
   - `contracts/orchrole/role-autonomy.md`, "A round the table holds", was not updated to match.
   - It says "Hold the run yourself only for a held round lym did not hold:" and then lists only two cases: an accept the verb refuses, and a Finalize halt out of fix rounds. A hold lym tried and failed is in neither.
   - It also says lym's held rounds get lym's `[operator] held` line. On a failed hold that line is posted anyway, and nothing tells the orch not to post a second one.

3. **LOW**: `internal/heddleengine/glossary.md:13` (the F6/F13 set).
   - It still says a task is made by "the operator … or the orch under full autonomy from the notes it can build on its own".
   - The fixed `board-policy.md` and glossary line 17 say the triage agent makes these tasks, and the orch only those of a handed-on line.

4. **LOW**: `internal/dobbyengine/triage.go:99-100`, the `TriageState.Held` comment (the F5/F6 set).
   - It says held notes "wait for the operator or the orch's own sweep".
   - The orch's sweep no longer exists. The dobby's sweep line now takes these notes.

The other searches turned up nothing stale: no `Swept` reader or "held once" wording remains, and `OwnerRefusal`'s two callers keep the same message.

Tool calls:
- grep for darn-only and orch-releases wording across `internal`, `contracts`, `docs` and `README.md`: my context held only the sites the fixer had read.
- grep for the old `Swept`, held-once, settled-unanswered and `OwnerRefusal` usages: callers outside the edited files were not in context.
- grep of `glossary-core.md` and the stale phrases: `glossary-core.md` had not been read, and I needed line numbers for the phrases.

No throwaway repository created.
