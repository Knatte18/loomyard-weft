```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed.

**MEDIUM: F1 and F2 together mean stopping a dobby now parks every batten run below it.**
- **Changed text:** `writeNotices` covering descendants (`internal/runproc/notice.go`), and `case stop.DeliberateStop:` returning a hand-back (`internal/sheddriver/driverules.go`).
- **Concrete case:** `lym` stops a beam's dobby through `runproc.EndRole(..., RoleDobby)`, from `stopBeamDobby` (`internal/loomcli/pawlwiring.go:520`, the pawl's `StopDobby`, paired with `StartDobby`) or `c.endDobby` (`internal/orchcli/cli.go:394`).
  - The batten pass and its loop are below the dobby, so they are signalled.
  - The loop now gets a notice under its own slug and marks a lym end.
  - The next pass after the dobby is back up reads `loop-ended-by-lym` with `deliberate_stop`. It hands the run back instead of re-stepping under Run-Shed's reinvoke policy, so each such run waits for a parent resume.
- **Why it is wrong:** nothing meant to end those loops as runs. The comment on `stopBeamDobby` says "no other process of the beam is signalled", and `EndRole`'s comment calls it the end of one part of a run "while the rest of the owner's processes go on". Without F1 the same stop read `loop-exited` and was re-stepped.
- **Not verified:** whether a pawl can stop the dobby while members are still running. The orch-side `endDobby` has no such guard that I read.

**LOW: the new driver-stencil sentence also covers a busy stop.**
- **Changed text:** `contracts/stencils/shed/shed-template-driver.md`: "A stop whose `loop` object carries `deliberate_stop` … is handed back … whatever its `kind`."
- **Evidence:** `loopExitStop` sets `obj.DeliberateStop` from the cause before its `failed.Busy` branch. A deliberate dead loop met while the run lock is held therefore prints `kind: busy` with `deliberate_stop: true`.
  - The stencil's `busy` rule ends the session with the teardown command and no park, while "handed back" means park.
  - The Go driver is unaffected, because its busy case comes first.

I found nothing wrong with the F3, F4, F5, F6, F7, F8 or F9 proposals.

No throwaway repositories created.

Tool calls made:
- One `grep`/`sed` over `pawlwiring.go`, `orchcli/cli.go` and the callers of `EndRole` and `EndSparing`: my context did not show who ends a dobby.
