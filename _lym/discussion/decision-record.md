## Goal

```markdown
## Seen

tenter's git-watch-closures design runs every start that carries a `git_check` section in a cgroup v2 child below tenter's own cgroup,
and freezes and kills it through `cgroup.freeze` and `cgroup.kill`.
A tented agent's own cgroup is the transient scope reed starts for its pane before it types the tent line:
`lym-pane-<shell pid>.scope`, or `lym-area-<hub>-pane-<pid>.scope` in a closed area,
both started over D-Bus `StartTransientUnit` on the systemd user manager (`internal/proc/processscope_linux.go`).
lym sets no `Delegate=` on them, and systemd says a process must not make child cgroups in a scope without it.
When the scope start fails, the pane launches uncapped and stays in the tmux server's cgroup (`internal/reedengine/panememory.go`),
which can be a login session scope that the user cannot write.

## Idea

- Set `Delegate=yes` on the `lym-pane-*.scope` and `lym-area-*-pane-*.scope` units lym starts.
- Refuse to tent a start that carries `git_check` when its scope start fails, rather than launch it uncapped.
- Nested tenter starts, which carry no `git_check`, stay as they are:
  they are frozen and killed with the outer start's cgroup.

Asked for by tenter's orch for its git-watch-closures run; lym's side of the freeze waits on the operator's word on that design.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - refused-strand-aborts-resume-loop (class design, severity MEDIUM, open in rounds 1)
  - revival-keeps-stale-scope-mark (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
