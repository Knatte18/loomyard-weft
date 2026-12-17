# Run every confined git of a host step through one tenter start

A host step that commits, resets, stages or merges on a confined session's worktree used to start tenter once for every git call it made.
A tenter start costs far more than the git it runs, so a step's cost grew with its number of git calls,
and the host merge and host git tests of `internal/fabricengine` spent most of their time in those starts.
Now one host step starts tenter once, whatever its number of git calls.
The host git policy, and what a confined git may reach, are unchanged.

## What changes

- `gitexec.Runner` (new, `internal/gitexec/runner.go`) starts one POSIX shell through a `Wrap`, such as a confinement, and runs every git command it is handed in that one start.
  The host writes each command's script and standard input into a private spool directory, sends the command's number on the shell's standard input, and reads the exit status back on its standard output.
  git's own output and error output go to spool files, which the host opens without following a link.
  Each command takes lym's hooks directory and overrides as `RunWrapped` gives them, refuses a remote subcommand the same way, and reports a non-zero exit as a `*GitError`.
  The shell starts at the first command or at `Start`; it runs under tenter's freeze verb when a git child would.
- `gitrepo.NewThroughRunner` returns a handle whose every local git goes through a `Runner`.
  `Repo` now holds the wrapped run as a function, so `NewConfined` keeps its behaviour.
- `fabricengine.HostGit` builds its confined handle on a `Runner` whose spool is the operation's stage directory, and `Close` ends the runner first.
  For every kind but a stage or a commit, the runner's start replaces the separate policy-check start `OpenHostGitFor` used to make, so a refused policy still changes nothing.
  A stage or a commit makes the start at its first confined git, as before.
  `HostGit.Wrap` becomes `HostGit.Runner`, and the confined reset of `webstercli` runs its git through that runner via `websterengine.NewWrappedGit`.
- `tenting.ForHostGit` reads the policy's `env.keep`, and `Confinement.KeptEnv` filters a variable list by it.
  The runner passes each command only the extra variables a tenter start would pass on.
  Before, tenter dropped `GIT_LITERAL_PATHSPECS`, which `gitrepo` sets beside `GIT_INDEX_FILE`.
  Passing it now would disable the `:(literal)` magic the merge stage relies on.

## Design decisions

- **Leftover processes end after each git.**
  With tenter's namespaces layer, the end of each per-git start ended every process that git left, such as a filter an embedded repository's config names.
  One long-lived start would let such a process live on into the step's later git runs, where it could change the stage's index copy after the host's gitlink check, or forge a later run's output file.
  The runner therefore sends SIGKILL to `-1` after each git when it runs in tenter's own PID namespace, which ends every process of that namespace except its init and the runner.
  The runner tells that namespace from its parent being PID 1 when it starts.
  Outside such a namespace its parent is never PID 1, so it kills nothing.
  Without the namespaces layer, processes already outlived a start, so nothing changes there.
- **The freeze hold covers the whole step.**
  The runner's one start goes under tenter's freeze verb when a git child would, so a matching `git_check` start is held for the step's life instead of once per git.
- **Spool files live in the operation's stage directory**, which the host git policy already grants the confined child.
  The host creates each request file fresh and opens each output file below the directory without following a link, refusing anything but a regular file.

## Tests

- `TestRunWrapped_StartsGitThroughTheWrapperWithLymsOverrides` gains a runner case.
  The same rows run through one `Runner`, and the case asserts a single wrapper start.
  It also covers standard input, an extra variable with a quote in its value, a variable the keep filter drops, a non-zero exit and the remote refusal.
- `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` gains `NoProcessAConfinedGitLeavesOutlivesThatGit`.
  Under the real host git policy, one git leaves a `sleep` behind, and the next git through the same runner finds it gone.
  It is skipped where tenter does not enforce namespaces.

## Measurements

`internal/fabricengine`'s full test run on the target machine, once before and once after:

| | Before | After |
|---|---|---|
| Package | 29.4 s (35.9 s wall), 127 passed | 25.4 s, one subtest failed |
| `TestHostMerge_StepsActOnTheOwnBranchOnly` | 11.1 s | 4.9 s |
| `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` | 10.0 s | 4.3 s |
| `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy` | 2.7 s | 7.5 s, of which 5.3 s is the failing subtest |

The after figures come from a failing run of the code before the last commit.
In that run, the new leftover subtest `NoProcessAConfinedGitLeavesOutlivesThatGit` failed, and its 5 s wait is inside the 25.4 s package time.
dash read the `-1` of `kill -s KILL -1` as no pid, so the runner killed nothing.
The last commit writes `kill -s KILL -- -1`.
That fix was checked only by running the host git test alone, where every subtest passed; the package was not measured again.
The before run took the package to 29.4 s, already within the 30 s target, so the after figure shows the drop rather than a crossing of that target.

## Merge danger

**Door:** two-way
**Blast radius:** hostgit
