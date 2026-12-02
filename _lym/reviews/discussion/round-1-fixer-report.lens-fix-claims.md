```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked each sentence the fix added or rewrote against the code at HEAD.

**MEDIUM — D9, the replay-loss bullet**
- **Changed text:** "fabric returns the replay's lost and refused changes to the board caller that ran the pull, and that caller appends one event per change after the pull returns".
- **Problem:** many Bolt pulls that replay a board change have no board caller, so the losses they report get no event, and D9 says nothing about them.
- **Evidence:** fabric's own hub pull runs `NewBolt(boardDir).Pull` at `internal/fabricengine/hubpull.go:128`. Other non-board callers do the same:
  - `internal/beamcli/dobbydeps.go:1056`
  - `internal/machinecli/cli.go:137`
  - `internal/adoptcli/caller.go:50`
  - `internal/battencli/catchup.go:176`
  - `internal/hubreconcile/walk.go:306`
  - `internal/fabriccli/fabric.go:702`

  Only `internal/boardengine` pulls through `board.go:308`, `ownerset.go:51/177` and `registrysetter.go:178`. The pull inside `fabricengine` cannot import `hubevents`, so for those pulls there is no caller above fabric to write the event.

**LOW — D9, the bullet on a run's own status writes**
- **Changed text:** "every pulled write through `Board.writePushed`, such as a landing's done mark through `SetStatusPushed` and `SetAheadOf`".
- **Problem:** that claim holds, since `board.go:250-269` routes both through `writePushed`. But other board writes also commit through `PullThenCommitWritten` outside the write section and outside `writePushed`. D9 still neither events nor excludes them, which leaves part of F12's premise open.
- **Evidence:**
  - Owner writes: `internal/boardengine/ownerset.go:177`.
  - Machine registration: `internal/boardengine/registrysetter.go:124-178`, whose doc comment says "one pull-first Bolt commit".
  - The pairing-teardown claim goes through `board.SetStatus` (`internal/pairteardown/claim.go:181`), so it is evented as a status change. That may be intended, but D9 does not say so.

**Claims that hold:**
- `SetRunStatus` is the run row's status write (`loomcli/wiring.go:245`, `pawlwiring.go:63`, `battencli/commitstatus.go:198`).
- `lock.AcquireWriteLockWithin` exists (`internal/lock/lock.go:62`).
- fabric imports `configengine` (`internal/fabricengine/config.go` and three sibling files).
- `configcli` holds set, unset and editor save (`configcli.go:159`, `:214`, `:221`).
- `Config.StrandName` exists (`boardengine/config.go:62`).
- The DOBBY program name is `DOBBY` (`internal/orchcli/notify.go:25`).

**Tool calls:**
1. grep for `SetRunStatus`/`SetStatus` callers and the DOBBY constant: my context lacked the row-status writers and the dobby's creel name.
2. grep for Bolt pull entry points and the packages that build a Bolt: my context lacked who runs a Bolt pull.
3. grep for `.Pull(` and `.PullThenCommitWritten(` callers: needed to confirm the non-board pullers.
4. grep for the signatures and docs in `ownerset.go` and `registrysetter.go`: needed to confirm the pulled board writes outside `writePushed`.

I created no throwaway repositories.
