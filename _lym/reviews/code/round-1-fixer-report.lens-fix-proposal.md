```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens. I challenged the reviewer's proposals that were carried out (F1, F2, F3, F4, F6, F7).

**Findings**

1. **MEDIUM** — `role-autonomy.md`, Releasing every other note, "A task in any other project is released only through that project … Release the project once each of those members qualifies" (F3, made immediate by F1's every-turn read).
   - **Summary:** a full-autonomy orch releases a freshly raddle-filed project on its next turn, closing the window for making it a beam first.
   - **Case:** raddle files a non-beam project with every part as a draft, and its members' `parent_beam` is the orch's worktree. Each member qualifies, so the orch releases the project, and dobby starts the tasks.
   - **Evidence:** `internal/loomengine/raddletable.go` (interactive mode) tells the operator "every task lands on the board as a draft, which the operator releases with `lym board set-status`, so a project can be made a beam before any of its tasks starts". `internal/loomshed/raddlefile.go:640` says "every filed task is draft until the operator releases it". The opening still reserves "a project or a raddle split" for the operator but does not protect this step. Before the fix, the section said a project's release "stays the operator's call".

2. **MEDIUM** — same section, "and each task the pass made or took for release before it that carries one" (F2) combined with "until then the whole project waits" (F3).
   - **Summary:** a later task can chain onto a task that this pass never releases, and then waits on it indefinitely.
   - **Case:** group A is promoted into project P, which also holds a draft member that does not qualify (it waits on a credential, or it is uncapped research), so P waits and A stays draft. Group B has no project and shares A's module label. A was "made" earlier in the pass, so B's `depends_on` names A. B is released and cannot start until the operator or an outside event unblocks P.
   - This is the harm F6 set out to remove. F6's exception covers only waits the note or draft already has that lead outside lym, not edges the chaining rule adds. The summary's "tasks … taken earlier in the same pass" has the same gap.

3. **LOW** — same section, "A task in any other project is released only through that project" (F3), against Triage of bug notes.
   - **Summary:** there are still two ways of releasing a project member.
   - **Evidence:** Triage says "It stays in the project of the kept note, or the project the hub's board rules name for bundled fixes." and then "Then release it.", which releases the member on its own. In that same bundled-fixes project, the new section releases only the whole project. That release also frees every other draft in it, and one waiting member holds back every non-bug group put there.

4. **LOW** — same section, "Leave a research note, or a draft task with profile `research`, whose body does not state an exact cap on runs, …" (F4).
   - **Summary:** a research note with nothing to run, such as a study of code or documents, is left waiting unless its body states a cap on runs, inputs, models, efforts and repeats.
   - **Evidence:** `board-policy.md` states the cap for "A bench, spike or other exploration", while profile `research` covers "studies, benches, spikes and trials". The section's opening says "enhancement and research notes alike".

I built no breaking case for F6 or F7.

Outside this lens: the every-turn read would also pick up the parent-decision notes that `orch-role.md` has the orch write as kind note, titled with the decision-note title. The section does not skip them, so they would be promoted as work.

Tool calls:
- One `grep`/`sed` over `internal/boardengine` and `internal/loomengine/raddletable.go`, for project statuses and the raddle draft-release wording; my context had only a truncated grep line of the latter.

I created no throwaway repositories.
