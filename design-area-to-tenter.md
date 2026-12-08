# Take the area kernel out of lym and call tenter

`area-to-tenter` · Note · enhancement, reed, config

Depends on: [`area-remove-landlock`](design-area-remove-landlock.md)

## What was decided (operator, 2026-12-07 and 2026-12-08)

The confinement kernel of lym's closed area (Landlock, seccomp, the ruleset, the contract) moves out of lym
into its own Go module, tenter (`Knatte18/tenter`), built and tested apart from lym.
tenter rewrites lym's own Landlock code in its own repository, reading a frozen clone of loomyard
at `9a1d2a46c7a8` (the landing of `area-shell-bashrc`), and never changes this repository:
loomyard itself removes the moved code from lym and makes lym a caller of tenter.

tenter knows nothing of what lym or any other program needs to reach, and ships no default grants.
Every start under tenter takes the full grant list (programs, files, folders, sockets) from its caller,
and refuses to start without one.
lym owns its whole list, the grants tenter once carried as defaults included
(`/dev/tty`, `~/.gitconfig`, `~/.config/git`, `~/.ssh/known_hosts`, `~/.ssh/config`, `~/.ssh/*.pub`, `/proc`, `/sys`, `/dev`, `/run`).

## Idea

Once tenter's first version is tagged, one task on this board:

- adds tenter as a dependency of lym, at the tagged version, imported as `github.com/Knatte18/tenter/tenter`;
- replaces the generic kernel parts of `internal/areaengine` with calls into tenter
  (kernel check, ruleset builder, grant types and loader, `Restrict`, `OpenBeneath`/`OpenRegularBeneath`, `GrantsOf`, `Contract`),
  handing it lym's full grant list at every start;
- removes the code tenter now owns from `internal/areaengine` and `internal/areacli`;
- keeps in lym what is lym's: its grant list, hub geometry turned into grants, the supervisor and its scopes,
  the inside test creel uses, `lym area deploy`, reed's view of the area, the narrowed session rulesets,
  and Claude's per-hub state home.

## The grant list moves out of the area's reach (operator, 2026-12-08)

lym inside the area can never widen what it may reach; only the operator adds to the grant list, from a host shell.
Today the list `area.grants` lives in the hub-wide config module `area` (`internal/areaengine/config.go`),
whose files sit in the hub, which every area session may write.
`lym area start` reads that list at the area's next start, and `checkStartInputs` (`internal/areacli/start.go`)
refuses only a write grant that reaches a host input.
So a session inside could add a read, exec or connect grant that the next start hands on.

The same task first checks whether anything already refuses or flags such a grant.
If nothing does, it keeps the grant list where the area cannot write it, such as beside the area file in lym's per-user config,
written only by `lym config area` from a host shell, and `lym area start` reads it only from there.
lym's supervisor, outside the area, reads that list and hands it to tenter.

## Waits on

It waits on tenter, which is outside this hub: ten:orch posts ly:orch the tag once `tenter-lym-gaps` and `tenter-program-tests` land.
