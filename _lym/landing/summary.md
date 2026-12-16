# Start the orch outside tenter so a tenting hub can restart it

With `shuttle.tenting` on, `lym beam start` in the prime after `lym beam stop --all` brought the dobby up but refused the orch.
The orch's git dir in the prime is the code store's common dir, where no session may start under tenter,
and the orch was started under tenter whenever the switch was on.
A tenting hub therefore lost its orch at every restart.

The orch now starts outside tenter whatever the switch says, in the prime and in a beam alike.
Every other session still starts inside tenter while tenting is on.

## Design

- `shuttleengine.Spec` gains `OutsideTenter`, which keeps every launch of the run outside tenter.
  `orchcli` sets it on the orch's spec.
  This follows the closed-area design, which runs the orch unconfined, rather than granting the prime's common git dir to tenter.
- The flag is copied into the run record as `RunState.OutsideTenter` (`outsideTenter`, omitted when false).
  The record carries it so that later paths, which have no spec at hand, keep the session outside:
  - Launch, resume and reprompt relaunch read it through the new `Runner.specConfined`, which replaces `launchConfined` at those call sites.
  - `TentingChanged` and `restartOnTentingChange` treat such a session as never wanting tenter,
    so turning the switch on no longer restarts the orch into tenter, and the orch's watcher has nothing to compare.
  - `reviveRecordingTented` replays a strand's line as with the switch off when the strand's record keeps it outside,
    found through the new `strandKeptOutsideTenter`.
    A failed record lookup other than a missing record logs a warning and revives as before.
- `strandbroker` carries the field through `Spec` and refuses it in a request (`RuleSpecField`),
  so a session inside a tent cannot ask the broker to start a session outside tenter.
- `docs/overview.md` and `orchcli/doc.go` now say the orch is outside tenter,
  and `docs/overview.md` no longer says a change of the switch restarts the orch's session.
  `shuttleengine/doc.go` and `orchengine/doc.go` describe the general `OutsideTenter` exception:
  a run whose record keeps it outside is never restarted by the switch and is revived outside tenter.
  The sentences in `orchengine/doc.go` just above that line still describe the watcher's restart in general terms.

## Tests

- `TestTentReach` pins that a launch and a resume that keep the session outside tenter start in the prime with no check start,
  and that the run is recorded untented with `OutsideTenter` set.
- `TestRevivalLine` pins that a strand kept outside tenter is revived without tenter's wrap and without a check start.
- `TestRunner_TentingChanged` pins that turning the switch on does not move such a session inside.
- `TestStart_NoStrandLaunchesAndSpawnsWatcher` pins that the orch's spec sets `OutsideTenter`.
- The `strandbroker` client and `TestDecide` tests pin the field's round trip and its refusal.

## To check by hand

- No test restarts a tenting hub's orch end to end: stop the orch, then start it again in the prime with `shuttle.tenting` on.
  The new tests pin the parts (the orch's spec, a prime launch and resume kept outside, the revival line, the switch change),
  not that sequence.
  Run `lym beam stop --all` and `lym beam start` in the prime of a hub with tenting on, and confirm the orch comes up.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
