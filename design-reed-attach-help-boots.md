# lym reed attach --help boots the session instead of printing help

`reed-attach-help-boots` · Task · bug, reed · starting · Worktree-Create

Depends on: [`darn-live-session-read-dead`](design-darn-live-session-read-dead.md)

## Seen

`lym reed attach --help` boots the hub's reed session and execs `tmux attach` instead of printing help
(lyt sandbox trial `area-trial-lyt`, report `docs/research/area-trial-lyt.md`).

## Idea

`--help` on `lym reed attach` prints the verb's help and starts nothing, as on every other verb.
