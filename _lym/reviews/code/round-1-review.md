---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: internal/tenting/tenting.go:17
    summary: The package doc claims no bash a tented program starts reads ~/.bashrc, but an interactive bash still reads it whatever SHLVL holds.
    fix: "In internal/tenting/tenting.go, change the package-doc line 'It gives an agent's program a shell level, so no bash it starts reads the user's ~/.bashrc, which no grant reaches.' to 'It gives an agent's program a shell level, so no non-interactive bash it starts on a socket reads the user's ~/.bashrc, which no grant reaches.' In internal/tenting/shelllevel.go, change the first doc line of innerShellEnv to 'innerShellEnv returns the variables that keep a non-interactive bash inside tenter from reading the user's ~/.bashrc.' Change comments only; no code changes."
    origin: handler
---

The diff makes the change the Goal asks for.
Every program inside tenter, whether an agent session, a revived session, a code run or the operator's tented session, now gets `SHLVL=1` from `forAgent`.
The two callers that used to replace `Confinement.Env` now add to it, so the variable reaches every start that `ForAgent` builds.
The shipped policy's `env.keep` (`internal/tenting/agentpolicy/grants.yaml:425`) does not list `SHLVL`, which confirms the stated root cause.

I ran bash 5.3 on a socketpair stdin, with `HOME` pointing at a scratch `.bashrc`:

| `SHLVL` | Started | `~/.bashrc` |
| --- | --- | --- |
| unset or `0` | directly or under dash | runs |
| `1` | directly or under dash | does not run |
| `1` | interactive `bash -i -c` | runs |

The last row is what F1 rests on.
The new hub test drives the real route: a tented `bash -c` with a socket on stdin, under the shipped policy.
Its `.bashrc` sits in the test's own temp `HOME`, and its stdout check also catches a readable rc file.
It sits in tier 1 and is non-parallel for the same reason its siblings are, and its file header is updated.

The `Root-Cause:` trailer names the dropped variable that the diff restores.
The `two-way` door holds: the diff changes no record format, no config meaning and no shipped policy.
The research preamble and its index entry carry the same new line, and the status stays `open`.

### [LOW] Package doc overstates which bash the shell level keeps from ~/.bashrc

**Location:** internal/tenting/tenting.go:17

**Issue:** `SHLVL` only gates bash's rc read for a non-interactive shell on a socket. An interactive bash reads `~/.bashrc` at any level; with `SHLVL=1` and a scratch `HOME`, `bash -i -c 'echo hi'` ran the rc file. The package-doc line says no bash the program starts reads the file, and the first line of `innerShellEnv`'s doc (`internal/tenting/shelllevel.go:12`) makes the same broad claim before its next line narrows it. The other prose the diff adds is accurate: `docs/overview.md`, `internal/shuttleengine/doc.go` and the research outcome line all describe the outermost-shell or shell-command route.

## Rejected

- The fork lenses raised no findings, so none are rejected. The correctness lens's note that `TestOperatorLaunchInTenter` reports a launch error once per expected argument is a reporting nit in test output, not a defect.
- The new hub test gets its own hub copy and tenter install. That is not redundant: it pins a reported defect that broke before, which PATTERN-test-speed allows a test of its own.
