# Share one tenter start among the confined gits of a host step

A host step that commits, resets, stages or merges on a confined session's worktree used to start tenter once per git call.
A tenter start costs far more than the git it runs, so a step's cost grew with its number of git calls,
and the host merge and host git tests of `internal/fabricengine` spent most of their time in those starts.

The confined git calls of a host step now share one tenter start, and each stage add has a start of its own.
A stage so starts tenter twice, and a records commit, which runs two adds, three times.
A wait on a lock another process holds, or a `git_check` start that registers during the step, can cause a further start.
The host git policy, and what a confined git may reach, are unchanged.

## What changes

- `gitexec.Runner` (new, `internal/gitexec/runner.go`) starts one POSIX shell through a `Wrap`, such as a confinement,
  and runs every git command it is handed in that shell.
  Each command's script, input and output pass through files in a private spool directory,
  while its number and exit status pass over the shell's pipes.
- `gitrepo.NewThroughRunner` replaces `gitrepo.NewConfined`, and `gitexec.RunWrapped` is removed.
- `fabricengine.HostGit` runs its confined git through a `Runner`, and `Close` ends it.
  `HostGit.Wrap` becomes `HostGit.Runner`, which the confined reset of `webstercli` uses through `websterengine.NewWrappedGit`.
- `OpenHostGitFor` makes the runner's start in place of the separate policy check, for every kind but a stage or a commit.
  A refused policy still changes nothing, also when the start goes under tenter's freeze verb.
  The start has a time limit.
- A host step ends its running start before it may wait on a lock whose holder that start could hold frozen.
  The confined reset takes its state lease before it opens the host git.
- `tenting.ForHostGit` reads the policy's `env.keep`, and each command gets only the extra variables it names.
  A tenter start per call already dropped the others, `GIT_LITERAL_PATHSPECS` among them,
  which would disable the `:(literal)` magic the merge stage relies on.

## Design decisions

- **A stage's add has a tenter start of its own.**
  The index stage and the records commit wait for that start to exit before their gitlink check,
  so inside tenter's PID namespace nothing the add left can answer for the check.
- **Leftover processes end after each git.**
  One long-lived start would let a process a git leaves behind live on into the step's later git calls.
  In tenter's own PID namespace, which the runner tells by its parent being PID 1, it sends SIGKILL to `-1` after each git.
  Without the namespaces layer it kills nothing, and processes already outlived a start there.
- **Every request and answer line carries a secret of its start.**
  A git's child can open the runner's pipes through `/proc` and write a forged line.
  The secret relies on the kernel refusing that child the shell's memory, as Yama's `ptrace_scope` of 1 or more does,
  and on tenter's PID namespace for the kill.
  A host without either is left exposed.
- **The freeze hold covers the runner's whole life.**
  A matching `git_check` start is held while the shell runs, not once per git.
  Known bound: a `git_check` start that registers between the runner's start and an index stage's add
  makes that add refuse on the index lock the stage itself holds.
  The index is left unchanged, and a retry works.

## To check by hand

- **Forged lines, `internal/gitexec/runner.go` and `internal/fabricengine/hostgit.go`.**
  Without the secret, a process a confined git starts could forge the runner's answer line through `/proc`,
  and a stage could pass its post-add gitlink check while its add still ran.
  The secret and the add's own start address this.
  The forged-line tests run the runner without tenter, not under the real host git policy,
  and no test pins that an add runs in a start of its own.
- **The 30 s target for `internal/fabricengine` has no after figure from a passing run of the current code.**
  See the measurements below.

## Measurements

`internal/fabricengine`'s full test run on the target machine, once before the change and twice after.
The first run after failed on defects since fixed and is left out; the After column is the second.

| | Before | After |
|---|---|---|
| Package | 29.4 s (35.9 s wall), 127 passed | 25.4 s (58.4 s wall), one subtest failed |
| `TestHostMerge_StepsActOnTheOwnBranchOnly` | 11.1 s | 4.9 s |
| `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` | 10.0 s | 4.3 s |
| `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` | 2.7 s | 7.5 s, of which 5.3 s is the failing subtest |

The after figures come from a failing run of earlier code.
In that run the leftover subtest `NoProcessAConfinedGitLeavesOutlivesThatGit` failed, and its 5 s wait is inside the 25.4 s.
dash read the `-1` of `kill -s KILL -1` as no pid, so the runner killed nothing; it now runs `kill -s KILL -- -1`.
That fix was checked by running the host git test alone, where every subtest passed.
The package was not measured again, also not after the add got a start of its own, which adds a start to each stage.
The before run's package time was already within 30 s.
These figures so show a drop in package time, not a crossing of the target, while wall time rose.

## Merge danger

**Door:** two-way
**Blast radius:** hostgit
