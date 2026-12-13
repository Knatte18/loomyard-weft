# Card 2 — gitexec-wrapped-run

**Create:**
- `plan:internal/gitexec#Wrap` -> `type Wrap func(program string, args []string) (string, []string, []string)`
- `plan:internal/gitexec#RunWrapped` -> `func RunWrapped(wrap Wrap, args []string, cwd, stdin string, extraEnv []string) (string, error)`
- `plan:internal/gitexec_test#TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides` -> `func TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides(t *testing.T)`
- `plan:internal/gitexec_test#TestRunWrapped_RunsTheWrapperUnderTenterFreeze` -> `func TestRunWrapped_RunsTheWrapperUnderTenterFreeze(t *testing.T)`
- `plan:internal/gitexec#StopReflogs` -> `func StopReflogs() (restore func())`
- `plan:internal/gitexec_test#TestStopReflogs_LaterGitWritesNoReflog` -> `func TestStopReflogs_LaterGitWritesNoReflog(t *testing.T)`

**Edit:**
- `internal/gitexec#gitCommandLine`
- `internal/gitexec#runAttempt`
- `internal/gitexec#confinedArgs`

**Extends:**
- `internal/gitexec/doc.go`

**Uses:**
- `internal/gitexec#childEnv`
- `internal/gitexec#RunWithEnv`
- `internal/gitexec#FreezeRefusedError`
- `internal/gitexec#freezeStartRefusedForEAGAIN`
- `internal/gitexec#SetLymBinaryForTest`
- `internal/gitexec_test#registerStaleStart`

**Intent:**
Give gitexec one way to start a local git child through a wrapper program, which D7's host-git confinement needs:
every host git child that reads or writes the worktree or its index runs under `lym tenter run`, and still takes lym's hooks directory and the program-running overrides, as for every git lym runs.

`Wrap` maps the program and the argument list git would start with onto the program and arguments that run it wrapped, plus variables for the wrapper's own environment.
`tenting.Confinement`'s `Wrap` (card 5) has this shape; gitexec imports tenting already (`freeze.go`), and tenting imports no gitexec, so the shape is a plain func type here.

`RunWrapped` runs args in cwd as a local subcommand: it checks git's floor, builds the argument list `runAttempt` builds (`confinedArgs`, so the hooks directory and the overrides are on the command line),
hands `"git"` and that list to wrap, and starts the program wrap answers with `childEnv(extraEnv)` followed by the wrapper's variables.
It feeds stdin as `RunStdin` does, and answers as `RunWithEnv` does: stdout, a non-zero exit as a `*GitError` beside the stdout, a git that could not start as the raw error.
A remote subcommand (`fetch`, `push`, `ls-remote` and the others `runCore` bounds) is refused with an error naming the unwrapped `Run` as the way forward, since no wrapped child reaches a remote (the host-git policy's network section is `access: none`).

**The freeze.** The wrapped child runs under `lym tenter freeze`, as every other local git child that takes lym's hooks does (`PATTERN-gitrepo-client-boundary`, unchanged; the decision record's added entry "Wrapped host-git runs stay under the freeze").
The freeze goes around the wrapper, never inside it, since tenter refuses a hold from inside a confinement: the started line is `lym tenter freeze -- <wrapper program> <wrapper args>`, run in cwd, which the verb matches starts against.
`gitCommandLine` takes the program beside the argument list, `runAttempt` passing `git`, so both runs decide the freeze in one place: on the same conditions, a start registered, Linux, outside a tent and outside a go test binary.
The wrapper's variables travel through the verb, which hands its command its own environment.
Under the verb, exit status 125 is a `*FreezeRefusedError` whether the verb refused or the wrapper's `tenter run` did, since both exit 125; its `Stderr` holds the refusing one's lines.
`fabricengine` checks the policy's approval before its first wrapped git (card 7), so an unapproved policy does not surface this way.
A start refused for EAGAIN is retried as `runSpawning` retries one.
`doc.go` gains a paragraph for the wrapped run, and its Tented starts section holds for it.

The first test, tier1, in `internal/gitexec`'s external test package (`gitexec_test`), runs `git config --get core.hooksPath` through a wrapper that answers `env` with a marker variable ahead of git's own argument list, in a scratch repository.
It asserts the output is lym's hooks directory (`HooksDir`), so the overrides travelled, and that the marker variable reached the child, read by `git var GIT_EDITOR` with the marker set as `GIT_EDITOR` in the wrapper's argument list.
A second marker, returned as the wrapper's own variable (`Wrap`'s third result, the slot `TENTER_CONFIG_DIR` travels in), is read the same way through `git var GIT_PAGER`, so dropping the wrapper's variables fails this test.
A `fetch` row asserts the refusal names the unwrapped run.
The second test, tier1, beside `TestRun_RunsGitUnderTenterFreezeWhileAStartIsRegistered` and on its stale-start rig, commits through `RunWrapped` with a wrapper that answers `env` ahead of git's list:
with the start over the repository it answers a `*FreezeRefusedError` and no branch exists, and with the start over another tree the commit lands.
Neither runs `tenter run`, and neither adds anything to a tier0 run.

**No reflog.** A host run writes no reflog, since git appends to one through a link planted in its place.
`StopReflogs` is a process-wide switch: until the returned restore is called, `confinedArgs` puts `-c core.logAllRefUpdates=false` on every git it builds arguments for, wrapped ones included.
A process that never calls it starts git as before.
The flag alone creates no reflog but still appends to one that exists (git-config(1)); the refusal of a linked one is card 7's.
`TestStopReflogs_LaterGitWritesNoReflog`, tier1, does not run in parallel, since the switch is process-global: with it on, an `update-ref` of a new branch through `Run` and one through `RunWrapped` each leave no file under `logs/refs/heads`, and after restore a third leaves one.

**ImpactSummary:** One new func type, one new run entry and one process switch that is off by default; `gitCommandLine` gains the program parameter, and its one caller passes `git`, so every existing run starts as before.

**Commit:** 2: Start a local git child through a wrapper program in gitexec
