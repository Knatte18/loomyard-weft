# Claude in the closed area starts in print mode, so login fails

`area-claude-login-print` · Task · bug, claude, process, reed

Depends on: [`area-shell-bashrc`](design-area-shell-bashrc.md), [`autonomy-answerer`](design-autonomy-answerer.md)

## What was seen (operator, 2026-12-07)

On the sandbox hub `lyt`, `lym beam start` stops naming the login step, as `area-claude-first-boot` built it.
The operator attached to the prime (`lym reed attach`), whose pane runs inside the closed area,
and ran `lym claude login B` there. Claude exited at once with:

```
Error: Input must be provided either through stdin or as a prompt argument when using --print
```

lym passes no `--print`: the login launch is `claude --settings <statusLine>` (`internal/claudecli/machine.go`, `startOperatorSession`),
so Claude chose print mode itself, which it does when its standard input reads as no terminal.
The same pane also printed `bash: /home/knatte/.bashrc: permission denied` (task `area-shell-bashrc`),
so the pane's shell starts without the operator's PATH, and `claude` may resolve to another binary than outside the area.

## Leads

- The area's Landlock rules (`internal/areaengine/ruleset.go`) grant `/dev/pts` and `/dev/ptmx` but not `/dev/tty`;
  a check that opens `/dev/tty`, or an ioctl on a terminal the domain does not cover, would make stdin read as no terminal.
- Which `claude` the area's PATH resolves to, and whether it is the one outside.

## Work

- Reproduce in a tmux-tier test inside an area, find why Claude reads stdin as no terminal there, and fix it,
  so `lym claude login <account>` inside the area opens Claude's interactive login.
- Cover it with one broad test: an interactive program started in an area pane sees its stdin as a terminal.

## Operator decision (2026-12-07)

This task stays in draft until `area-outside-needs-survey` has reported and the operator has held its design round.
It is then rewritten into, or merged with, the one combined fix that round decides.
