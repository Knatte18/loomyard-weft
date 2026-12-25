# Study what goal-driven agent work needs, and what lym lacks for it

`goal-driven-research` · Task · research, orch, workspaces · starting · Worktree-Create

## Question

What does it take for a set of agents to work by itself, for hours, from one prompt to a stated goal, such as a small game?
What of that does lym have, and what is missing?

## What to find out

### 1. How others do it

Look for tools, published experiments, papers and first-hand write-ups where agents worked for a long time towards a goal.
Cover at least these points, each with its source:

- how the goal is stated, and how it is made checkable;
- how the work is split, and who makes the next round of work;
- who decides that the goal is reached, and how that judge is kept independent of the builders;
- how state survives a full context and a restart;
- how agents working at once avoid breaking each other's work;
- how the result is tried for real, such as starting a game, playing it and looking at screenshots;
- what stops a run that goes in circles, and what limits its time and usage;
- what a person still had to do by hand, what it cost, and what went wrong.

Tell what a source measured or showed from what it only claims.
Include what Claude Code offers itself, such as `/goal` and workflows.

### 2. What lym has

For each point above, name what lym has today, read from the code and not from the docs alone.
Look at least at projects and beams, the dobby, the orch and its handoffs, the autonomy module and its table,
triage of notes into tasks, the review rounds, the gates and the sandbox hubs.

### 3. What is missing

- One table: what is typically needed, what lym has, what is missing, and roughly how large the missing part is.
- For each gap, the options with a recommendation.
- The decisions the operator must take, as short questions.
- The smallest first version worth trying, and what the trial should show.

## Design so far

The note `project-goal` holds what the operator has decided and what is only proposed.
Take the decided points as given, but say so when the findings speak against one.
Weigh the proposed points freely.

## Bounds

- A study only: change no code and start no trial.
- Requests to outside services never name the operator, their projects or their repositories.
- Commit the report under `docs/research/`.
