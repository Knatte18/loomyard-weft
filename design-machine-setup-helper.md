# Help a new machine install what lym and its hubs need

`machine-setup-helper` · Task · enhancement, cli, tools · starting · Worktree-Create

Depends on: [`tent-git-shim-broker`](design-tent-git-shim-broker.md)

## Seen

A new machine needs the programs lym and its hubs' languages use, and nothing in lym checks or installs them.
The farm's setup script installs a farm machine's packages, but a hub's own machine gets no such help.
`docs/research/harness-gap-survey.md` ranks the gap at about 300 to 500 lines.

## Idea

A verb that finds what a new machine lacks for lym and its hubs and helps install it, not only reports it:
the operator sees little use in a check alone (operator, 2026-12-14).
