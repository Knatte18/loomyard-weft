# A shell in the closed area reads the host bashrc and is denied

`area-shell-bashrc` · Task · bug, reed, process

Depends on: [`area-outside-needs-survey`](design-area-outside-needs-survey.md), [`autonomy-answerer`](design-autonomy-answerer.md)

## What was seen (operator, 2026-12-07)

On the sandbox hub `lyt`, `lym reed attach` in the prime opens a pane inside the closed area whose shell prints
`bash: /home/knatte/.bashrc: permission denied`.
The area's Landlock domain denies the operator's home, and the pane's bash still tries to read the host's `~/.bashrc`.

## Idea

Start every shell in the area with an rc file the area owns, or with `--norc`,
so a pane opens with no denied read and with the environment the area means it to have.

## Operator decision (2026-12-07)

This task stays in draft until `area-outside-needs-survey` has reported and the operator has held its design round.
It is then rewritten into, or merged with, the one combined fix that round decides.
