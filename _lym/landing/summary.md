# Mark goal projects on the board and show their goal and progress

A project driven by a goal read as any other beam, and its goal stood only inside the body.
Every place that shows a project now tells a goal project apart and says where its goal stands.

- **The mark.** The heading or line ends in `GOAL:` and one of: `not approved yet`, `working towards it`, `reached`,
  or `stopped by` and what stopped it: a used-up limit, two evaluations in a row without progress, or a park.
  It shows in `README.md`, the project's file, `lym board list --text` and `find --text`, the hub view and `board.html`.
  The JSON of `lym board list` carries it as `goal_mark`.
- **The goal.** Its text stands right under the project's heading, labelled `Goal`, everywhere but in the one-line list.
  The project's file no longer repeats the `## Goal` section further down.
- **The progress.** The front page counts the must checks and should checks that have passed on one line.
  The project's file and the hub view add each check with its latest answer, and the hours, runs and evaluations used.
  Before the first evaluation they say that no check has been tried yet.
- **An unreadable form.** The project shows the mark `its form cannot be read` with the parser's message,
  keeps its body whole, and the board still renders.

## Design decisions

- All of it is computed at render time in `internal/boardengine/goalview.go`, from the stored goal, evaluations and budget.
  No field is added to `board.json`.
  The rendered `board-data.js` gains a `goal` value on each project.
- A project counts as a goal project when its body holds the heading `## Goal` or its goal is approved.
  A project that uses that heading for free text, with no checks, therefore shows as one whose form cannot be read.
- A park counts as something that stops the work, and a done project whose goal was not reached reads as stopped.
- On the front page the goal's own headings shift below the project's, and a code block left open is closed,
  so a goal's text cannot disturb the rest of the page.
- In the hub view a folded project keeps the mark alone, and a done project carries it after its title.
- `board.html` shows the mark, the goal and the count of checks passed, not each check.

No new top-level test is added: the existing tests of the goal form, the standing, the list verbs and the board panel
now also check what is shown.

## Not run

The changed packages pass `go vet`, but their tests were not run before this description was written.
The look of the hub view and of `board.html` was not checked in a browser.

## Merge danger

**Door:** two-way
**Blast radius:** board
