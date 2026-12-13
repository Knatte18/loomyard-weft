## Goal

```markdown
## Aim

Between tenter's clean git check of a worktree and lym's own git run there, a tented agent can still plant a hook or a program-running config key, which lym's host git would then run outside the tent.
The operator accepted tenter's freeze design on 2026-12-11: lym runs every host git child in a worktree with a tented start, the pusher and the gate's fingerprint included, only while tenter has frozen that start's cgroup after a clean git check, and thaws it after.

## Built already

lym's side of tenter's `git_check` design is in place (7eea2dd20):
the pane scopes lym starts are delegated, so tenter can make a child cgroup in them,
and a strand whose policy holds a `git_check` section is refused when its pane scope does not start.

tenter's freeze is on tenter's main as 8d88a7b, with f8f7dfc (a cgroup per `git_check` start) and 2342cfe (index and places checks).
lym pins tenter by commit, so bump `go.mod` to 8d88a7b or a later main commit, or to the tag v0.4.0 if tenter has cut it by then.

## tenter's freeze contract

`tenter freeze [-C <dir>] [--] <command> [<args>]`:

- It matches the registered `git_check` starts (registration under the user's runtime dir `tenter/`) by trees, write grants, git and common dir, redirect paths and index gitlinks.
- It freezes each match's cgroup, refuses while a git lock is held, runs the full check, runs the command in its own cgroup outside every start, then thaws.
- It exits with the command's status, 125 on a refusal or an unsettled path, and runs the command directly when no start matches.
- The hold times out after 10 s.
- Every `git_check` start needs a writable own cgroup, clone3 (Delegate=yes on a systemd scope) and the Landlock layer; a nested `git_check` start refuses.

tenter's README states the contract; check the code at the pinned commit before relying on it.

## Conditions (operator decision 2026-12-11)

- The freeze has a hard timeout; on timeout tenter thaws and lym's git does not run.
- tenter refuses rather than freezes while a process of the start holds a git lock (index.lock or a ref lock) in the worktree.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F10 (class decision, severity MEDIUM, open in rounds 2)
  - quarry-delta-git-runs-unfrozen (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-1aebb4 -->
- Ruled by arbiter on 2026-12-13, on finding F3, at round 1 at Code-Bouncer of run git-under-tent-freeze: Accept the gap: quarry's delta read runs its git unfrozen, as the Bound line in internal/gitexec/doc.go states. Keep that line and the summary's bullet. The fix belongs in quarry and goes to a follow-up.
  Follow-up work outside the run, filed as the board note git-under-tent-f-followup-1aebb4 (Run quarry's delta git through lym's git exec core).
<!-- /lym:ruling arbiter-r1-1aebb4 -->

<!-- lym:ruling parent-de0420 -->
- Ruled by parent on 2026-12-13, on finding F3: Accept quarry's delta git outside gitexec as a named Bound in internal/gitexec/doc.go; a tented agent cannot write the git config, hooks or attributes drivers that a host git read would run, so the gap is small
  Follow-up work outside the run, filed as the board note quarry-delta-git-frozen Run quarry delta git under the tent freeze.
<!-- /lym:ruling parent-de0420 -->

<!-- lym:ruling arbiter-r2-fea116 -->
- Ruled by arbiter on 2026-12-13, on finding F10, at round 2 at Code-Bouncer of run git-under-tent-freeze: Accept the gap, as rulings arbiter-r1-1aebb4 and parent-de0420 on F3 already do: quarry's delta read runs its git unfrozen, as the Bound line in internal/gitexec/doc.go states. Keep that line and the summary's bullet. The quarry fix is already filed as a board note.
<!-- /lym:ruling arbiter-r2-fea116 -->
