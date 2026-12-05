# A run strips the outputs of a Jupyter notebook the operator asked it to edit

`notebook-strip-outputs` · Task · feature, gate, landing · starting · Worktree-Create

Depends on: [`pytest-counter`](design-pytest-counter.md)

## Operator decision (2026-12-05)

A Jupyter notebook is made lean only when the operator asks for that notebook to be edited:
then its outputs are deleted, figures, printed results and execution counts alike.
Every other notebook stays untouched, other people's above all, even when a run reads it.
Outputs checked into git are clutter, and in the operator's Python repository they run to gigabytes of figures.

## Idea

When a task asks to edit a notebook, lym clears that notebook's outputs before the change lands,
the way `jupyter nbconvert --clear-output` or `nbstripout` does, and a gate refuses that notebook if it still holds outputs.
A run never changes a notebook its task does not name for editing.
Agents and reviewers read a notebook's code cells, never its outputs.