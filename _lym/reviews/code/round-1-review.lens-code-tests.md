```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

Per critical behaviour, the test that pins it:

- **`login` on a terminal under the readable summary hands Claude the terminal as stdout (the fix).** Pinned by the new last step of `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` (`internal/claudecli/operator_test.go:130-155`).
  - That step builds a root that calls `UseReadableOutput` and runs `claude login 3` over a pty.
  - It requires `stdin terminal, stdout terminal\n`.
  - Without the fix, the verb's output is the `*output.SummaryWriter` that `readable.go:56-57` installs. `os/exec` then puts a pipe in front of the fake, so `[ -t 1 ]` fails and the log reads `stdout no terminal`. The step would fail, so it pins the fix.
- **`run` gets the same terminal.** `loginCmd` and `runCmd` both go through `runOperatorSession` (`machine.go:184,206`), and the changed call site at `machine.go:224` is the only path. The login step covers it. A separate run step would be redundant, so no finding.
- **`TerminalWriter` passes through a writer that is not a summary.** Covered by the existing `execute("login", "3")` step (`operator_test.go:104-106`), which runs over a `strings.Builder`, expects exit 0 with no output and records one session. A wrong unwrap would break that step. This is no critical behaviour on its own.
- **`SummaryWriter.Underlying`.** Reached only through `TerminalWriter`, and covered by the pty step above. Per the rules, it gets no test of its own.

Narrow tests added: none. The diff adds no test function, only a step inside the existing broad test, and `terminal_*_test.go` are support files.

Findings: none.

Tool calls: none.
