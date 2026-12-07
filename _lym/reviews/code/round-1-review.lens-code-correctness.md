```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff's correctness through the code-correctness lens.

**Per function or branch: the case I ran, and whether it is correct**

- `clihelp.TerminalWriter`, `*output.SummaryWriter` branch. Input: the summary that `UseReadableOutput` installs over the terminal `*os.File`. It returns `s.out`, the `*os.File` itself, so `os/exec` passes the descriptor straight through with no pipe. Correct.
- `clihelp.TerminalWriter`, other-writer branch. Input: a `*strings.Builder`, as the earlier `execute` steps of the test hand it. It is returned unchanged, so behaviour matches the base. The other input was the `*os.File` an operator verb's output stays when `--envelope` is set or the output is no terminal. That file is returned as is, and the child gets the descriptor. Correct.
- `clihelp.TerminalWriter` with a nil writer. This cannot happen: `cmd.OutOrStdout()` never returns nil. No finding.
- `output.SummaryWriter.Underlying`. Input: the writer from `NewSummaryWriter(f)`. It returns `f`. Correct.
- `runOperatorSession`, the changed call, on the success path with `login 3` on a terminal:
  - Nothing is written to stdout before the child starts. The chooser writes its prompt to `cmd.ErrOrStderr()`. So the summary holds no bytes that could print after the child's output.
  - After the child exits, nothing more is written on success.
  - On the failure path, where `startOperatorSession` cannot start the binary, `output.Err(out, …)` goes through the summary writer. The summary is still at line start, because the child's bytes bypassed it. The envelope prints as its summary. Correct.
- `runOperatorSession`, prompt-for-account path. Stdin and stderr are the cobra reader and writer. In `cmd/lym` they are `os.Stdin` and `os.Stderr`, and the diff leaves them unchanged, so they are already the terminal. Correct.
- `runOperatorSession` under `--envelope`, or on a non-terminal output. There is no summary, so the writer is passed as is, the same as at base. Correct.
- `openTerminal` on Linux:
  - On success, the master's cleanup is registered first and the terminal end's second. LIFO order closes the terminal end first, then the master, and neither leaks.
  - If `TIOCSPTLCK` or `TIOCGPTN` fails, `t.Fatalf` fires and the master's cleanup still closes it.
  - If opening `/dev/pts/N` fails, `Fatalf` fires and the master is closed.
  
  Correct.
- `openTerminal` on non-Linux. `t.Skip` calls `runtime.Goexit`, so `return nil` is never reached. Failures recorded by the earlier steps still fail the test, because a skip after `t.Errorf` reports FAIL. Correct.
- The test's last step:
  - `clihelp.Execute(root, terminal, …)` sets out and err to the terminal. `root.SetIn(terminal)` sets stdin.
  - `PersistentPreRunE` runs `UseReadableOutput` on the login command, whose operator annotation makes it a summary writer over the pty file.
  - `TerminalWriter` unwraps it, so the fake claude sees `[ -t 0 ]` and `[ -t 1 ]` as true and writes `stdin terminal, stdout terminal`.
  - Without the fix, stdout is a pipe and the log reads `stdout no terminal`, so the assertion fails.
  - The fake script overwrites `terminalLog` with `>` on each start, so the last start's line is the one read.
  
  Correct.
- Fake script on the earlier non-terminal steps. It writes `stdin no terminal, stdout no terminal`, which the last step overwrites, and none of those steps asserts it. Correct.

**Findings**

None.

**Tool calls**

None: everything the procedure needed was already in the inherited context. I created no throwaway repositories.
