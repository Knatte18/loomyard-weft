---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/claudecli/terminal_linux_test.go#openTerminal
    summary: The pseudo-terminal opener copies, in a second package, the /dev/ptmx steps internal/reedengine's pty harness already holds, against PATTERN-test-isolation's shared-support rule.
    fix: "Create one kit package under internal/testkit/, such as internal/testkit/ptykit, with a Linux-only file (//go:build linux) that exports an opener taking *testing.T. It opens /dev/ptmx, clears TIOCSPTLCK, reads TIOCGPTN and opens /dev/pts/<n>, registers t.Cleanup closes for both ends, and returns the master and the terminal end as *os.File. It imports only os, strconv, testing and golang.org/x/sys/unix, never os/exec, which the testkit import rules bar. Delete internal/claudecli/terminal_linux_test.go and have operator_test.go call the kit. In internal/reedengine/attachgeometry_integration_test.go#startInPTY, replace the open, unlock, number and terminal-end steps with the kit call, and keep there its TIOCSWINSZ sizing on the returned master and its process start. Drop startInPTY's own master.Close() calls on those error paths, since the kit's cleanups close both ends. Unverified: that the kit's cleanup order suits startInPTY's existing teardown of the master and the process; read its t.Cleanup registrations when moving the steps."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/claudecli/terminal_other_test.go#openTerminal
    summary: On every OS but Linux the new terminal step calls t.Skip by design and turns the whole broad test into a skip, against PATTERN-test-speed's No test skips by design.
    fix: "Delete internal/claudecli/terminal_other_test.go. In internal/claudecli/operator_test.go, wrap the last step, from the openTerminal call through the terminal-log assertion, in if runtime.GOOS == \"linux\" { ... }, so the step is not run on other platforms and no t.Skip is called; runtime is already imported there. Since the opener then compiles only on Linux, the step's call must compile everywhere: with F1's kit, give the kit a non-Linux file (//go:build !linux) whose opener has the same signature and calls t.Fatal, naming that a pseudo-terminal opens only on Linux, and is never reached behind the GOOS guard."
---

### [BLOCKING] The pseudo-terminal opener is duplicated per package

**Location:** `internal/claudecli/terminal_linux_test.go#openTerminal`

**Issue:** `PATTERN-test-isolation` says test support used by two or more packages lives in one kit under `internal/testkit/<kit>/` and is never duplicated per package.
`internal/reedengine/attachgeometry_integration_test.go#startInPTY` already opens `/dev/ptmx`, clears `TIOCSPTLCK`, reads `TIOCGPTN` and opens `/dev/pts/<n>`.
The new `openTerminal` repeats those four steps in `internal/claudecli`.

### [BLOCKING] The terminal step skips the whole test off Linux by design

**Location:** `internal/claudecli/terminal_other_test.go#openTerminal`

**Issue:** `PATTERN-test-speed`, in "No test skips by design", allows a skip only for a prerequisite the host lacks.
A step bound to one OS must not be generated on another.
`openTerminal` on non-Linux calls `t.Skip` as a design choice, so `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` reports SKIP after its earlier steps ran and passed.

## Rejected

None of the fork findings were rejected. The other three lenses reported no findings.

The focus questions were each driven and settled with no finding:

- Other operator verbs: `configengine.DefaultEditor`, `reedcli.runAttachChild`, `areacli/attach.go` and `areacli/session.go` already wire `os.Stdin`, `os.Stdout` and `os.Stderr` to their interactive children. No other verb hands an interactive child `cmd.OutOrStdout()`. Login and run share `runOperatorSession`.
- Writers on the login and run paths:
  - `TerminalWriter` unwraps the one `SummaryWriter` that `UseReadableOutput` installs.
  - Standard input and standard error are `os.Stdin` and `os.Stderr` under `cmd/lym`'s root.
  - The account prompt writes to standard error.
  - Nothing reaches standard output before the child starts, so the summary holds no text then.
- The test:
  - The new step fails without the fix, because stdout would be a pipe.
  - On non-Linux, failures from the earlier steps still report FAIL after the skip; F2 covers the skip itself.
  - `InstallReadableOutput` and `Command()` touch only the test's own root, so no process-wide state leaks.
  - `lym gate test --tier 1 ./internal/claudecli` passed.
- Research outcome lines: the repository's subject is lym itself, and its index names runs by slug, so the `area-claude-login-print` slug follows the convention and is no tooling-name finding. The status stays `open` with the index outcome opening `open;`, as `PATTERN-research-preamble` requires.
