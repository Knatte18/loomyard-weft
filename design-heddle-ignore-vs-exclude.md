# Ship the gitignore-or-exclude rule to every hub

`heddle-ignore-vs-exclude` · Note · enhancement, heddle

## Operator decision (2026-12-11)

What would show that lym or LoomYard was used to develop a repository goes in the repository's `.git/info/exclude`.
What every developer of the repository needs ignored, with or without lym, goes in its committed `.gitignore`,
such as `node_modules/`, a build's output or a virtual environment.

## Idea

lym ships this as a heddle entry to the agents file of every hub, so a writer on any hub adds an ignore in the right file.
lym's own code already keeps its paths in `info/exclude` (`docs/overview.md`); this entry covers what a writer adds.
