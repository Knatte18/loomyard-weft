# Getting started omits the plugin install and two setup refusals

`getting-started-setup-gaps` · Task · enhancement, docs · starting · Worktree-Create

Depends on: [`readme-current`](design-readme-current.md)

The getting-started guide omits three things a new setup meets:

- `update-plugins.sh` only refreshes plugins already installed, so the guide must give the plugin install itself.
- `update-plugins.sh` refuses a HEAD that is not on `origin/main`.
- A records repository that is not empty needs `--force-bootstrap`.

Check each against the code and add them to the guide.