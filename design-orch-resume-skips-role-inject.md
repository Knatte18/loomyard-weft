# A resumed orch session gets the role and note injection again

`orch-resume-skips-role-inject` · Task · enhancement, orch, shuttle · starting · Worktree-Create

Depends on: [`orch-exit-stops-or-relaunches`](design-orch-exit-stops-or-relaunches.md)

## Seen (operator, 2026-12-05)

When an orch or beam is restarted and lym resumes the orch's recorded session, so the session keeps its context,
the session still gets the full start injection again: the role, the skill list, templates and the rest.
That repeats what the context already holds and spends tokens on every restart.

## Idea

On a SessionStart whose source is `resume`, lym's hooks inject nothing the session already read:
no order to read the role and the note, no skill loading line.
At most one short line says the session was resumed and what changed since, if anything, such as a new handoff note.
A start whose source is `startup`, `clear` or `compact` keeps today's injection.
Part of what a resume shows may come from Claude Code itself, such as its skill and tool listings;
the task finds which part is lym's and changes only that, and says which part lym cannot change.
