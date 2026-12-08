## Goal

```markdown
## What was decided (operator, 2026-12-07 and 2026-12-08)

tenter (`Knatte18/tenter`) owns the confinement kernel.
lym's own Landlock and seccomp code is removed (662f724f2), and `areaengine.CheckConfinement` now refuses every area start, naming tenter.
tenter knows nothing of what lym or any other program needs to reach, and ships no default grants.
Every start under tenter takes the full grant list (programs, files, folders, sockets) from its caller,
and refuses to start without one.
lym owns its whole list, the grants tenter once carried as defaults included
(`/dev/tty`, `~/.gitconfig`, `~/.config/git`, `~/.ssh/known_hosts`, `~/.ssh/config`, `~/.ssh/*.pub`, `/proc`, `/sys`, `/dev`, `/run`).
tenter is compiled into the lym binary as a library; lym does not use `cmd/tenter`.
lym moves to a newer tenter version only through a task of its own.

## Idea

Once tenter's first version is tagged:

- add tenter as a dependency of lym, at the tagged version, imported as `github.com/Knatte18/tenter/tenter`;
- wire the area parts 662f724f2 kept to tenter, handing it lym's full grant list at every start;
- lift the refusal in `areaengine.CheckConfinement` that keeps `area.enabled` hubs from starting.

## The grant list moves out of the area's reach (operator, 2026-12-08)

lym inside the area can never widen what it may reach; only the operator adds to the grant list, from a host shell.
Today the list `area.grants` lives in the hub-wide config module `area` (`internal/areaengine/config.go`),
whose files sit in the hub, which every area session may write.
`lym area start` reads that list at the area's next start, and `checkStartInputs` (`internal/areacli/start.go`)
refuses only a write grant that reaches a host input.
So a session inside could add a read, exec or connect grant that the next start hands on.
Check first whether anything already refuses or flags such a grant.
If nothing does, keep the grant list where the area cannot write it, such as beside the area file in lym's per-user config,
written only by `lym config area` from a host shell, and have `lym area start` read it only from there.
lym's supervisor, outside the area, reads that list and hands it to tenter.

## Restore the area integration tests

662f724f2 removed `TestArea` from `internal/areacli`, so the kept area parts have no integration test:
the `lym area deploy` flow and its deploy record, the Slack relay as the supervisor's child,
the cap-memory and kill-scope refusals, host exits that take no command, and the attach scope.
Once an area starts again, add integration tests of these flows back;
the deleted `TestArea` at 662f724f2^, with its `newDeploySource` and `hostDeploy` helpers, is the starting point.

## Docs left behind by 662f724f2

- `docs/overview.md` still says the attach client restricts itself before it becomes tmux,
  and still describes `docs/area-contract.md` as what a confined process may reach: bring both in line with tenter.
- `CheckConfinement`'s way forward names `lym config area --set enabled=false`, which fails from a `--hub-path` caller outside the hub;
  if a refusal stays after this task, its way forward must work from there.

## Version

tenter v0.1.0 (`github.com/Knatte18/tenter`, tag at 9256c9b) confines the filesystem only; pin `go.mod` to it.
Its `tenter.Version` constant still reads `0.0.0-dev`; a later tag corrects it, so lym never relies on that constant.
This task takes v0.1.0 and writes no network or environment policy (operator, 2026-12-08);
moving to tenter's network confinement, and the `env` and `network` sections it adds to the grants file, is `area-network-policy`'s.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - creel-dir-rule-wider-than-intent (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-083fbf -->
- Ruled by arbiter on 2026-12-08, on finding F2, at round 1 at Code-Bouncer of run lym-calls-tenter: Keep the write rule on the hub's creel directory at internal/areaengine/ruleset.go:70 (option a), since tenter v0.1.0 has no narrower access name and the record makes a tenter upgrade its own task; the fixer replaces "a little wider" in _lym/landing/summary.md under Design decisions with the plain statement that the area may make any regular file, directory, symbolic link or fifo in its creel directory, where the removed ruleset allowed only make-socket and remove-file, and keeps F1's assertion that a file write there succeeds.
  Follow-up work outside the run, filed as the board note lym-calls-tenter-followup-083fbf (Narrow the area's creel directory rule to sockets).
<!-- /lym:ruling arbiter-r1-083fbf -->
