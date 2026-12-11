---
dispositions:
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
---

## Changes

- F21, fixed as proposed:
  - Card 6 drops `DriverGUID` from `Worktree` and gives `Record` a `Driver` bool that card 7 sets from `loomengine.IsDriverStrand` of the record's name.
  - `Decide`'s `loom-resume` rule and its `TestDecide` row read `Driver`.
  - Card 7's step 2 sets `Driver` on each converted record, and `facts` no longer reads any reed engine `Directory`.
  - The overview's "Relaunch targets" says the driver is found by its record's name.
- F22, fixed as proposed:
  - Card 8's `loom-driver` and `loom-resume` lines call `c.refuseRestart` after the arm, before any start or wake, and record a refusal as the failed result with the buffer's text.
  - `loom-resume` takes `loomengine.LoomBootstrapLock(c.location)`, passes it to `refuseOverUnfinishedMerge` and releases it on every path out.
  - The runner passes the verb's `cmd.Context()`, since the exit holder is unexported in `clihelp`.
- Self-check follow-ups:
  - Card 8 says `refuseRestart` takes the context, a buffer and the verb, judges the run `c.arm` armed, and cites `start.go:641`.
  - Card 8's `Uses` gains `refuseRestart`, `retryStart` and `LoomBootstrapLock`.
  - Card 6's `Decide` refuses a start in the driver role, with a `TestDecide` row, so a tent cannot make a record that passes the `Driver` test.

## Self-check

- fix-consistency: no findings.
- fix-claims, MEDIUM: `refuseRestart` described as taking the target run. Fixed.
- fix-claims, MEDIUM: exit holder "built as `clihelp.ExecuteIn` builds one" cannot be built from loomcli. Fixed, the runner passes `cmd.Context()`.
- fix-proposal, MEDIUM: a start spec with role `driver` gives a tent-made record `Driver` true. Fixed with own change: `Decide` refuses the driver role in a start. A one-driver-record requirement was not added, since the refusal closes the case alone.
- fix-proposal, LOW: `start.go:551` is the retry site. Fixed, cites `start.go:641`.
- fix-proposal, LOW: duplicate of the claims MEDIUM on `refuseRestart`'s arguments. Fixed.
- fix-affected-set, LOW: card 8's `Uses` lacked the new dependencies. Fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
