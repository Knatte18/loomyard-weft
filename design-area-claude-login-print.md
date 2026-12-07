# lym claude login hands Claude a pipe as stdout, so Claude starts in print mode

`area-claude-login-print` · Task · bug, claude, process, reed

Depends on: [`area-shell-bashrc`](design-area-shell-bashrc.md)

## What was seen (2026-12-07)

`lym claude login <account>` makes Claude exit at once with
`Error: Input must be provided either through stdin or as a prompt argument when using --print`.
The survey `docs/research/area-outside-needs-survey.md` showed it fails the same with the closed area off:
lym hands Claude a pipe as standard output on any terminal (`UseReadableOutput` in `internal/clihelp/readable.go`,
used by `startOperatorSession` in `internal/claudecli/machine.go`), so Claude takes print mode.

## Operator decision (2026-12-07)

This is the login verb's fault, not the area's; it is fixed outside the area.

## Work

- An operator verb that starts an interactive program, such as `lym claude login`, hands it the terminal itself,
  not the readable-output pipe.
- One broad test: an interactive program the verb starts sees its stdin and stdout as a terminal.
