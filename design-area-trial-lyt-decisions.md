# Decide on the lyt tenter trial: steps 4 to 7 and four faults

`area-trial-lyt-decisions` · Note · feature

Depends on: [`area-trial-lyt`](design-area-trial-lyt.md)

Report: docs/research/area-trial-lyt.md.

Steps 1 to 3 and 8 are green; steps 4 (closed means closed), 5 (daily use), 6 (creel) and 7 (cost) are not run.

Findings that ask for a decision:
- Run steps 4 to 7 in a second trial with an agent not held by a pause; step 4 needs an agent that tries reads outside its grants.
- A task filed by another hub's agent is held by the hub orch, and the held agent's question to its parent goes unanswered at autonomy off.
- A writer session may not set a task profile or run settings.
- lym reed attach --help boots the reed session and execs tmux attach instead of printing help.