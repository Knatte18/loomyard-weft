# Run lym's git under tenter freeze while a git_check start is registered

A tenter start whose policy holds a `git_check` section has its trees checked for git plants at its start.
Between that check and lym's next host git in the same tree, the tented program could still plant a hook,
or a config key that runs a program, and lym's git would run it outside the tent.
tenter's `freeze` verb closes that gap: it freezes every start that can write what a command reads, checks it,
runs the command and thaws the start.
On Linux, outside a tent, lym now runs `gitexec`'s git children through that verb while a `git_check` start
is registered, which covers the pusher, the gate's fingerprint and the other callers of `gitexec`'s run path.
A few read-only spawns stay direct, as listed below.

## What changes

- **tenter pin.** `go.mod` requires tenter's main at 6fcfd55, which carries `tenter freeze` (8d88a7b),
  the cgroup per `git_check` start (f8f7dfc), the index and places checks (2342cfe) and the verb's later fixes.
  The agent policy's comments on `/dev/pts` now describe the private devpts instance; the grants are unchanged.
- **Freeze in `gitexec`.** While tenter's registration directory, `tenter/` under the user's runtime directory,
  holds a `*.json` registration file, every git child `runAttempt` starts runs as `lym tenter freeze -- git <args>`
  in the call's directory.
  The new `freeze.go` decides this and builds the command line.
  The config listing, the `--version` probe and `remote get-url` still spawn git directly:
  none of them runs a hook or a program a repository's config names.
- **Refusal.** Exit 125 from the verb means it refused and ran no git.
  `gitexec` returns it as the new `*FreezeRefusedError`, carrying the verb's lines, and never as a `*GitError`,
  so `errors.As(err, &gitErr)` still means git ran.
  The verb refuses while a start holds a git lock, when its 10 s hold times out, when its check cannot settle a path,
  and when it cannot make the command's cgroup.
  It also refuses while a matching start is orphaned or unsettled, or its registration lock stays held,
  and its line names the way forward.
- **Retry and stall bound.** A git the verb could not start for EAGAIN is retried as a direct start is.
  Under the verb, a remote call's 30 s stall bound runs from git's own start, which a `GIT_TRACE` file reports,
  so the holds do not count against it.
  The loop that waits for that start is listed in `PATTERN-daemon-wakeups` and its test.
- **Direct git.** A process inside a tent (`LYM_TENTED` set), a host off Linux and a go test binary run git directly.
- **Docs.** `gitexec`'s package doc gains a `# Tented starts` section.
  `PATTERN-gitrepo-client-boundary`'s Repository programs rule and its `PATTERN.md` line name the freeze.
- **Test.** `internal/gitexec/freeze_linux_test.go` runs tenter's real verb through the package's test binary,
  which `TestMain` now dispatches to tenter's command as the lym binary does.
  Over a stale registration covering the repository the commit is refused and leaves no branch.
  Over a registration of another tree the verb runs git, and inside a tent git runs directly.

## Design decisions

- **Wrap only while a registration file stands.** Spawning lym around every git call costs a process start,
  so a host with no `git_check` start pays no such cost.
  A start that registers after the look is not frozen for that git,
  which is the bound tenter's own verb has when it matches no start.
  An unreadable registration directory counts as holding a start, and the verb decides.
  With `XDG_RUNTIME_DIR` set, the test pins lym's directory rule to tenter's:
  if either moved, the refused row would run git.
  The `/run/user/<uid>` fallback is not exercised.
- **Tented processes skip the verb.** tenter refuses a hold from a process in a `tenter-` cgroup,
  and a tented lym's git is confined with it already.
- **A lym binary that cannot be found while a start is registered fails the call**, rather than running git unfrozen.
- **The verb finds the repository from the call's directory alone.**
  A call that names a repository with `--git-dir` from another directory is matched by its directory;
  the package doc names this bound.
- **quarry's delta read is not covered.** `planglyph.Delta` reaches git through quarry's own `exec.Command`,
  outside `gitexec`, as it already sat outside lym's hooks override; the package doc names it as a bound.

## To check

- quarry's delta read in `internal/planglyph/delta.go` spawns its own git in a task worktree, so it runs unfrozen.
  Covering it needs that git to go through `gitexec`.
- `LYM_TENTED` is set only on a start that runs an agent's session.
  lym's git inside another confinement, such as a worktree-code run, would go through the verb while a start
  is registered, where tenter may refuse it.
  Whether any such run calls lym's git was not checked.
- The new test drives a stale registration, not a running start,
  so freezing and thawing a live agent around lym's git is not exercised here.

## Merge danger

**Door:** two-way
**Blast radius:** machine

Every git call through `gitexec`'s run path goes through the changed `runAttempt`.
While a `git_check` start is registered, a lym process that cannot make a child of its own cgroup,
such as one in an undelegated scope, has each git call that matches a start refused with the verb's cgroup line.
Each frozen call also stops the matching agent from the freeze until git has ended
and the start is re-recorded and thawed, which for a fetch or push can last up to the remote deadline.
