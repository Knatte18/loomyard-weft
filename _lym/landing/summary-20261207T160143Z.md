# Hand Claude the terminal when `lym claude login` or `run` starts it

`lym claude login <account>` made Claude exit at once with
`Error: Input must be provided either through stdin or as a prompt argument when using --print`.
On a terminal, an operator verb's output is the readable-summary writer that `UseReadableOutput` installs.
`startOperatorSession` handed that writer to `claude` as its standard output.
The writer is no `*os.File`, so `os/exec` put a pipe between Claude and it,
and Claude takes an output that is no terminal for its print mode.
`lym claude run` started Claude the same way.

## Changes

- `internal/output/summarywriter.go`: `SummaryWriter.Underlying` returns the writer the summaries go to.
- `internal/clihelp/readable.go`: `TerminalWriter` returns the writer an interactive program a command starts takes as its standard output:
  the terminal beneath a readable summary, or the command's output as it is when no summary wraps it.
- `internal/claudecli/machine.go`: `runOperatorSession` hands Claude `clihelp.TerminalWriter(cmd.OutOrStdout())`.
  Standard input and standard error were already the terminal.
- Package docs of `clihelp` and `claudecli` state the rule.
- `docs/research/area-outside-needs-survey.md` and its index entry record that its login finding is acted on;
  the study stays open for its other findings.

## Design decisions

- The verb unwraps the summary writer instead of opting out of the readable summary.
  A refusal of `login` or `run` on a terminal still prints as its readable summary,
  and any later verb that starts an interactive program needs only the same call.

## Tests

`TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` gains a last step.
It runs `login 3` under a root that installs the readable summary as `cmd/lym`'s root does,
over a fresh pseudo-terminal as standard input and output.
The fake `claude` records whether its standard input and output are terminals,
and the step requires `stdin terminal, stdout terminal`.
The pseudo-terminal opens only on Linux; elsewhere the step skips.

## Merge danger

**Door:** two-way
**Blast radius:** claudecli
