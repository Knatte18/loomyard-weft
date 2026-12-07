# Hand Claude the terminal in `lym claude login` and `lym claude run`

On a terminal, `lym claude login <account>` made Claude exit at once with
`Error: Input must be provided either through stdin or as a prompt argument when using --print`.

An operator command's output on a terminal is the readable-summary writer (`output.SummaryWriter`).
The verb passed that writer to `claude` as its standard output, so `os/exec` put a pipe between them
and Claude started in print mode.
`login` and `run` share this launch path, and both now hand Claude the terminal beneath the summary writer.
The closed area is not the cause: the failure also happens with it off.

## Design

- `clihelp.TerminalWriter` unwraps a `SummaryWriter` and returns any other writer as it is.
  `login` and `run` pass their output through it.
  The summary writer gains `Underlying()` for it.
- Whatever Claude writes to standard output goes to the terminal directly, never through the summary rendering.

## Tests

- The operator-verb test now ends, on Linux, with a `login` on a pseudo-terminal under the readable summary.
  Its fake `claude` must see a terminal on both standard input and standard output.
- The pseudo-terminal opener moves out of the reed attach harness into the new `internal/testkit/ptykit`,
  which both tests use.

## To check by hand

- Run `lym claude login <account>` and `lym claude run <account>` on a real terminal with the real `claude`.
  The added test uses a fake `claude` and drives `login` only.

## Merge danger

**Door:** two-way
**Blast radius:** claudecli
