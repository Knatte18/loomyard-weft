# Run lym's git under tenter freeze while a git_check start is registered

A tenter start whose policy holds a `git_check` section has its trees checked for git plants at its start.
Between that check and lym's next host git in the same tree, the tented program could still plant a hook, or a config key that runs a program, and lym's git would run it outside the tent.
tenter's `freeze` verb closes that gap: it freezes every start that can write what a command reads, checks it, runs the command and thaws the start.
lym now runs its git children through that verb, so the pusher, the gate's fingerprint and every other caller of `gitexec` are covered.

## What changes

- **tenter pin.** `go.mod` requires tenter's main at 6fcfd55, which carries `tenter freeze` (8d88a7b), the cgroup per `git_check` start (f8f7dfc), the index and places checks (2342cfe) and the verb's later fixes (6fcfd55).
  The agent policy's comments follow tenter's lym-agent copy at that commit; the policy itself is unchanged.
- **Freeze in `gitexec`.** Every git child `runAttempt` starts runs as `lym tenter freeze -- git <args>` in the call's directory while tenter's registration directory, `tenter/` under the user's runtime directory, holds a `*.json` registration file.
  The new `freeze.go` decides this and builds the command line.
  The config listing, the `--version` probe and `remote get-url` still spawn git directly: none of them writes or runs a program.
- **Refusal.** Exit 125 from the verb means it refused and ran no git.
  `gitexec` returns it as the new `*FreezeRefusedError`, carrying the verb's lines, and never as a `*GitError`, so `errors.As(err, &gitErr)` still means git ran.
  The verb refuses while a start holds a git lock, when its 10 s hold times out, when its check cannot settle a path, and when it cannot make the command's cgroup.
- **Direct git.** A process inside a tent (`LYM_TENTED` set), a host off Linux and a go test binary run git directly.
- **Docs.** `gitexec`'s package doc gains a `# Tented starts` section.
  `PATTERN-gitrepo-client-boundary`'s Repository programs rule and its `PATTERN.md` line name the freeze.
- **Test.** `internal/gitexec/freeze_linux_test.go` runs tenter's real verb, through the package's test binary, which `TestMain` now dispatches to tenter's command as the lym binary does.
  Over a stale registration covering the repository the commit is refused and leaves no branch.
  Over a registration of another tree the verb runs git, and inside a tent git runs directly.

## Design decisions

- **Wrap only while a registration file stands.** Spawning lym around every git call costs a process start, so a host with no `git_check` start pays nothing.
  A start that registers after the look is not frozen for that git, which is the bound tenter's own verb has when it matches no start.
  An unreadable registration directory counts as holding a start, and the verb decides.
  The test pins lym's directory rule to tenter's: if either moved, the refused row would run git.
- **Tented processes skip the verb.** tenter refuses a hold from a process in a `tenter-` cgroup, and a tented lym's git is confined with it already.
- **The lym binary not found while a start is registered fails the call**, rather than running git unfrozen.
- **The verb finds the repository from the call's directory alone.** A call that names a repository with `--git-dir` from another directory is matched by its directory; the package doc names this bound.
- **quarry's delta read is not covered.** `planglyph.Delta` reaches git through quarry's own `exec.Command`, outside `gitexec`, as it already sat outside lym's hooks override; the package doc names it as a bound.

## Merge danger

**Door:** two-way
**Blast radius:** gitexec

Every git call lym makes goes through the changed `runAttempt`.
While a `git_check` start is registered, a lym process whose own cgroup it cannot write children in, such as one in an undelegated scope, gets every git call refused with the verb's cgroup line.
Each frozen call also stops the matching agent for the length of tenter's full check.
