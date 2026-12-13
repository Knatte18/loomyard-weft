# Card 2 — gitexec-wrapped-run

**Create:**
- `plan:internal/gitexec#Wrap` -> `type Wrap func(program string, args []string) (string, []string, []string)`
- `plan:internal/gitexec#RunWrapped` -> `func RunWrapped(wrap Wrap, args []string, cwd, stdin string, extraEnv []string) (string, error)`
- `plan:internal/gitexec_test#TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides` -> `func TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides(t *testing.T)`

**Extends:**
- `internal/gitexec/doc.go`

**Uses:**
- `internal/gitexec#runAttempt`
- `internal/gitexec#childEnv`
- `internal/gitexec#RunWithEnv`

**Intent:**
Give gitexec one way to start a local git child through a wrapper program, which D7's host-git confinement needs:
every host git child that reads or writes the worktree or its index runs under `lym tenter run`, and still takes lym's hooks directory and the program-running overrides, as for every git lym runs.

`Wrap` maps the program and the argument list git would start with onto the program and arguments that run it wrapped, plus variables for the wrapper's own environment.
`tenting.Confinement`'s `Wrap` (card 5) has this shape; gitexec imports tenting already (`freeze.go`), and tenting imports no gitexec, so the shape is a plain func type here.

`RunWrapped` runs args in cwd as a local subcommand: it checks git's floor, builds the argument list `runAttempt` builds (`confinedArgs`, so the hooks directory and the overrides are on the command line),
hands `"git"` and that list to wrap, and starts the program wrap answers with `childEnv(extraEnv)` followed by the wrapper's variables.
It feeds stdin as `RunStdin` does, and answers as `RunWithEnv` does: stdout, a non-zero exit as a `*GitError` beside the stdout, a git that could not start as the raw error.
A remote subcommand (`fetch`, `push`, `ls-remote` and the others `runCore` bounds) is refused with an error naming the unwrapped `Run` as the way forward, since no wrapped child reaches a remote (the host-git policy's network section is `access: none`).
It runs no freeze verb: tenter's freeze holds a start only under a policy with a `git_check` section, which the host-git policy lacks (D7).
`doc.go` gains a paragraph for the wrapped run.

The new test, tier1, in `internal/gitexec`'s external test package (`gitexec_test`), runs `git config --get core.hooksPath` through a wrapper that answers `env` with a marker variable ahead of git's own argument list, in a scratch repository.
It asserts the output is lym's hooks directory (`HooksDir`), so the overrides travelled, and that the marker variable reached the child, read by `git var GIT_EDITOR` with the marker set as `GIT_EDITOR` in the wrapper's argument list.
A second marker, returned as the wrapper's own variable (`Wrap`'s third result, the slot `TENTER_CONFIG_DIR` travels in), is read the same way through `git var GIT_PAGER`, so dropping the wrapper's variables fails this test.
A `fetch` row asserts the refusal names the unwrapped run.
It runs no tenter and adds nothing to a tier0 run.

**ImpactSummary:** One new func type and one new run entry beside the existing ones; no existing caller changes.

**Commit:** 2: Start a local git child through a wrapper program in gitexec
