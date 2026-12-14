# Send a tented session's git writes through a git shim and the broker

A tented session now finds a `git` of lym's first on its PATH.
For the session's own code store it forwards these forms to creel's daemon, which runs them on the host:

- `add` with paths, `-A` or `-u`;
- `commit` with its message from `-m` or `-F`, optionally with `-a`, `--allow-empty` or `--no-verify`;
- `reset` with `--soft`, `--mixed` or `--hard` and an optional commit.

Any other flag on these is refused, such as `add -f`, `add -p`, `commit -s`, `commit --no-edit` or `reset --keep`,
and so is a commit given paths or no message.
A `reset` given paths passes to the real git.
The shim also refuses a closed list of other write forms, each with a way forward, and passes everything else through.
Other repositories, such as the records worktree and throwaway repositories under `.scratch/`, pass through untouched.
This lets a session keep committing with plain `git` without needing its own write access to refs.

What a tented session notices:

- `push`, `fetch`, `pull`, `merge`, `rebase`, `stash`, `update-ref`, `commit --amend`
  and branch or tag writes are refused in the code store.
  `contracts/orchrole/role-beams.md` and the shed driver guide now send those steps to a host shell.
- Every brokered operation is refused in the prime, stages included.
- A forwarded commit runs `pre-commit`, `prepare-commit-msg` and `commit-msg` inside the tent.
  The host runs no hook, and `post-commit` does not run.
- A brokered commit or ref-moving reset adds no entry to the worktree's `HEAD` reflog, though the branch's reflog has it.
- A code store that tracks a submodule refuses a stage whose pathspecs reach it.
- The `internal/gitshim` package doc records the cost, each a median of 20 runs on one machine:
  `git rev-parse HEAD` takes 14 ms through the shim against 1 ms with the real git,
  and a one-file `git commit -m` takes 201 ms through the broker against 5 ms.

## Design notes

- **The shim is not the boundary.**
  This change does not narrow the agent policy's write grants on the code store's `objects`, `refs` and `logs`.
  A session that calls the real git by its full path can therefore still write them,
  and can forge the reflog entries and tracking refs that the reset rules read.
  The `internal/gitshim` package doc says the grants refuse such writes, which the shipped policy does not yet do.
- **Typed request.** The `broker-git` verb carries a stage, commit or reset, with no argv, environment or file name.
  The daemon places the caller by credentials and identity record, and finds its own branch without following HEAD.
- **Admission.** `strandbroker.Decide` refuses a commit or ref-moving reset off the own branch or mid-operation.
  A ref-moving reset is also refused below origin's tracking tip (or, without one, the merge base with the parent),
  and its target must be in the branch's history or in a reflog entry the host wrote.
  A reset to the own tip or to HEAD's commit moves no ref and gets neither check.
  A stage that reaches a nested repository or gitlink is refused.
- **Moved ground.** A ref-moving reset reads the floor again, origin's tip included, once it holds the push locks.
- **One real git.** `gitexec.RealGit` skips shim directories for every unwrapped `gitexec` spawn and for the shim.
- **PATH.** Sessions get the shim directory ahead of their pane's own PATH; code that lym runs has it stripped.
- **Reflogs.** The creel daemon now turns reflog creation off for every git it starts, since git would follow
  a symlink a session planted where a new log would go.
- `tenter` moves to v0.5.0 for the `git_shim_dir` grant.
  `PATTERN-gitrepo-client-boundary`, `PATTERN-strand-broker`, `PATTERN-cwd-resolution`, `PATTERN-lym-files`
  and `PATTERN-cli-cobra` are updated.

## Tests

- The `Decide` table: `internal/strandbroker/decide_test.go`.
- The shim's reading of a call: `internal/gitshim/read_test.go`.
- Stage, commit and reset on a real repository: `internal/fabricengine/broadhostgitrequest_linux_test.go`.
- End to end on a real reed server and creel daemon: `internal/creelcli/smoke_broker_gitshim_test.go`.
- The real-git resolver: `internal/gitexec/realgit_test.go` and `realgit_spawn_test.go`.

## To check by hand

- **Hub policy.** A hub's `_tenter/grants.yaml` needs the `git_shim_dir` placeholder and the `git-shim-dir` grant,
  copied from `internal/tenting/agentpolicy/grants.yaml` and approved with `lym tenter approve`.
  Without them that hub's starts write no shim script.
  If another hub on the machine already wrote it for the same lym binary,
  check that `git` in the unupdated hub's sessions does not fail with permission denied.
- **`core.hooksPath=/dev/null`.** A commit with it must succeed;
  `runCommitHooks` in `internal/gitshim/run.go` reads a path below a file as holding no hook.
- **Agent instructions naming refused git forms.** Check that no instruction under `contracts/`,
  beyond the two edited, still tells a tented agent to run a form the shim refuses.
- **A refused `commit -a` can leave its stage.** `readCommitAhead` in `internal/gitshim/run.go` stops before the stage
  on an unfinished operation, a detached HEAD or a message that is empty or unreadable.
  A HEAD on another branch or a failing hook still leaves the changes staged, where git would not.
- **Session PATH.** In a live tented session, `PATH` should be the shim directory followed by the pane's own entries,
  not a replacement of them (`internal/tenting/paneline.go`).

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
