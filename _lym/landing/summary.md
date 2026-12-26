# Mark goal projects and show their goal and progress

A project driven by a goal looked like any other beam, and its goal was buried in the body.
The README, the project's file, `board.html`, `lym board list --text` and the hub view now mark such a project
with `GOAL:` and where the goal stands:

- not approved yet;
- working towards it;
- reached;
- stopped, by a used-up limit of its own, a stall, the budget of an approved goal above it, a park,
  or the project being done.
  When a task under the project has a run status, a mark that names any of these causes but a done project
  adds that the tasks already started can still land.

All views but the list also show the goal's text under the project's heading, with the count of must and should checks passed.
The project's file and the hub view add each check with its latest answer and the hours, runs and evaluations used of the budget.
Before the first evaluation they say that no check has been tried yet.
In the hub view, a folded project shows the mark alone, and a done one has it after its title.

## Design

- A project is a goal project when its body holds a `## Goal` heading or its goal is approved.
  Projects without a goal show no mark and no goal.
- Nothing new is stored.
  `list` gains a `goal_mark` field, and each project in the board view gains a `goal` object.
- A goal form that cannot be read shows the mark and the fault, leaves the body whole, and does not stop the rendering.
- The project's file leaves the `## Goal` section out of the body when it shows the goal above.
- The render-time line of every markdown board file now also covers the hours used:
  "every age and any hours used on this page are as of then".

## To check by hand

- No page was opened in a browser, so the look of the goal in `board.html` and the hub view is unchecked.
- No test asserts the mark of a goal stopped by a park, by a done project or by the budget of a goal above it,
  or the ending that says started tasks can still land (`goalStateText` in `internal/boardengine/goalview.go`).
  Check in particular that a used-up budget above a goal project shows as `stopped by the budget of <slug>`.

## Merge danger

**Door:** two-way
**Blast radius:** board
