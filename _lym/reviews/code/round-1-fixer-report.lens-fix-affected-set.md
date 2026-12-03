```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning the set searches behind the review findings to see whether the fix covers every member.

Unchecked findings: F2 and F5 got no new search. F2 concerns a single assertion the context already shows removed, and F5 is a single line that `validate-description` accepted. F1, F3 and F4 were searched.

1. **LOW**
   - Changed text: `internal/heddleengine/board-policy.md` Notes rules (F1).
   - Summary: the board command skill still states the operator-only rule with no word of the full-autonomy exception.
   - Evidence: `plugins/ly/skills/board/SKILL.md:229-232`, under "Tasks from a run session", reads "The roles `orch` and a numbered orch role such as `orch-2` are exempt. Only the operator decides what becomes a task." The board policy sends its reader to `ly:board` for the commands, and the orch under `full` now merges and promotes bug notes without the operator. The sentence sits in a section about run sessions, so it can be read as limited to them.

2. **LOW**
   - Changed text: `contracts/orchrole/role-autonomy.md:150`, "Beyond a merge task and the promotion under A Sketch a motif run left, this is the one place you make a task" (F4), and the matching sentence added to `_lym/landing/summary.md`.
   - Summary: the board policy still names triage as the only exception to the operator deciding which notes become a task, while the changed line now counts the Sketch promotion as a task the orch makes itself.
   - Evidence: `internal/heddleengine/board-policy.md:31-35` reads "Which notes become a task, and when a task is released for its run, is the operator's call: … The one exception is the orch under full autonomy: it bundles the bug notes a `[dobby triage]` line … lists". `role-autonomy.md`, "A Sketch a motif run left", has the orch run `lym board promote` itself, and `internal/boardengine/doc.go:390-392` says that promotion makes the task and releases it. The conflict between the policy and the Sketch follow-up predates this round.

No other member found for F3: the searches turned up no other summary of the board policy that says "wait for approval" or "named go-ahead". `contracts/orchrole/orch-role.md:40` ("Once the operator approves a task, release it") is covered by `role-autonomy.md`'s opening statement that it is the exception where the role waits for the operator's word.

Tool calls (3):
- grep for operator-only release, bundle and promote rules across `contracts/orchrole`, `internal/heddleengine`, `internal/dobbyengine`, `internal/orchengine`, `docs/overview.md` and `plugins`: the context held only the board policy and autonomy files.
- grep for policy-summary and task-making phrases across `internal`, `contracts` and `docs`: needed to find other summaries (F3) and other task-making statements (F4), which the context did not show.
- read `plugins/ly/skills/board/SKILL.md:200-250` and `contracts/orchrole/orch-role.md:28-52`, plus a grep for "only the operator" and "operator's call": the context showed neither file's text.

No throwaway repository was created.
