# A run strips every output from a Jupyter notebook it changes

`notebook-strip-outputs` · Note · feature, gate, landing

## Operator decision (2026-12-05)

Every Jupyter notebook a run works on is kept lean: its outputs are deleted, figures, printed results and execution counts alike.
Outputs checked into git are clutter, and in the operator's Python repository they run to gigabytes of figures.

## Idea

When a run's change touches an `.ipynb` file, lym clears that notebook's outputs before the change lands,
the way `jupyter nbconvert --clear-output` or `nbstripout` does, and a gate refuses a changed notebook that still holds outputs.
A notebook the run does not touch stays as it is.
Agents and reviewers read a notebook's code cells, never its outputs.