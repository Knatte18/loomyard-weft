---
round: 1
focus:
  - "Operator verbs outside `claudecli`: the board entry speaks of any operator verb that starts an interactive program. Search every command that hands a child process `cmd.OutOrStdout()`, `cmd.ErrOrStderr()` or a writer derived from them (editors, pagers, shells, tmux attach, ssh, other logins), and settle whether each such child sees a terminal under the readable summary."
  - "`internal/claudecli/machine.go` and `clihelp.TerminalWriter`: settle whether the writer reaching `startOperatorSession` is the terminal on every path of `login` and `run`, including the prompt-for-account path, any further wrapper around the summary writer, standard input and standard error, and text the summary writer still holds when the child starts."
  - "`internal/claudecli/operator_test.go` with the two `terminal_*_test.go` files: settle whether the new step fails without the fix, what a non-Linux run reports for the earlier steps once `openTerminal` skips, and whether the process-wide state `clihelp.InstallReadableOutput` and `Command()` touch leaks into other tests."
  - "`docs/research/README.md` and `docs/research/area-outside-needs-survey.md`: check the changed outcome text against the rubric's `Names of the tooling` bullet, the repository's own convention for outcome lines, and what the diff bears out."
---

The diff is small: one call site, one new helper pair and its test.
The main open questions are whether the fix covers every verb the board entry reaches and whether the test pins the behaviour.
