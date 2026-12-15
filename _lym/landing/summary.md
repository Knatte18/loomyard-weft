# Tenting state n/a without Landlock, and a tenting switch in Reed

On a kernel without Landlock ABI 9 (Linux older than 7.1), a tented start used to go on with tenter's `not enforced` line.
The session looked tented, and its file grants were not enforced.
The older check on the per-user state directory could also refuse such a start.

Tenting now has three states, resolved from `shuttle.tenting` and one kernel probe per process:

- `on`: the switch is on and the kernel enforces tenter's grants.
- `off`: the switch is off.
- `n/a`: the kernel cannot enforce tenter, or the host is not Linux.
  Sessions and the code lym runs for them start outside tenter whatever the switch says, with no check start, refusal or warning.

## What changes

- `internal/tenting` gains `KernelEnforces`, which asks tenter's `LandlockABI` and `CheckKernel` once per process.
  `Check.LandlockMissing` is removed.
- `internal/shuttleengine` gains `TentingState` (`TentingOn`, `TentingOff`, `TentingNotApplicable`) and `Config.TentingState`.
  Every place that read the switch to decide on tenter now tests for `TentingOn`:
  launch, revival, code runs, Go-cache creation, and the operator launch in `internal/claudecli`.
  `checkStart` drops its Landlock leniency, since a start no longer reaches it in `n/a`.
  The prime refusal and `tentGuards` apply only in state `on`.
- `internal/beamcli` (dobby's login renewal and tenter-policy watch), `internal/creelengine` and `internal/creelcli`
  (daemon start and tented-sender reading) read the state the same way.
- `internal/machinesetup` reports the Landlock and TIOCSTI items as `n/a` on a kernel tenter refuses, instead of `refused`.
  `Result.Complete` counts `n/a` as complete, so `lym machine setup` no longer exits non-zero for it.
- Reed's status bar line 3 gains a tenting switch after the autonomy buttons.
  It shows `on` and `off` buttons, one lit, or a plain `n/a` with no click range.
  The hub's watchdog pushes the state into the server-global `@lym_tenting_state`, as it does the farm and sync fields.
- A click runs the new hidden `shuttle tenting-set` verb.
  It writes `shuttle.tenting` in the hub's default layer through `lym config shuttle --layer default --set`,
  via the new `hubgeom.SetTenting`, so the switch is hub-wide.
  A click on the value already held, or in state `n/a`, writes nothing and shows a message on the bar.
- The hub view's tenting switch shows `n/a` with no write on such a machine, and the action refuses a write posted from an older page.
- Docs and the pattern files (`PATTERN-agent-addressing`, `PATTERN-strand-broker`, `PATTERN-tent-git-writes`),
  the package docs and `docs/hub-view.md` are updated to the three states.

## Design decisions

- The kernel is probed in `internal/tenting`, once per process, and everything else asks `TentingState`.
  A seam on `tenterSeams` lets tests stand in for the kernel.
- `n/a` replaces a refusal in `lym machine setup` rather than adding one:
  lym runs on such a machine as anywhere else, so a non-zero setup exit there would be the refusal this change removes.
- The Reed switch writes only the hub's default layer, the one layer `configengine` takes the key in
  (`internal/configengine/layers.go`).
  It therefore applies to every machine of the hub, which is why a machine in `n/a` cannot write it.

Closes nothing tracked.

## To check by hand

- Not run on a real kernel older than 7.1 (such as OSL46): start a tented session there and confirm it starts untented,
  Reed shows `n/a`, and `lym machine setup` exits zero.
- Click the Reed switch on a Landlock-capable machine and confirm the bar and `shuttle.tenting` in the default layer follow it.
- `internal/machinesetup`'s kernel items now read `n/a` where the earlier check read `refused`.
  Confirm that reversal of the earlier setup verdict is intended; a non-zero exit on such a machine is gone.
- Raw reads of the switch remain on purpose in four places, and each should feed the state or compare the written value:
  `tentingNow` in `internal/shuttleengine/config.go` (its result goes through `state`),
  `HubNeeds.Tenting` in `internal/machinecli/setup.go` (`internal/machinesetup` then judges the kernel),
  the click's already-held test in `internal/shuttlecli/tentingset.go`, and the tented-sender reading in `internal/creelengine`.
  Confirm that last one tests tenting on, not the raw switch, as `PATTERN-agent-addressing` now words it.
- The one `PATTERN-tent-git-writes` bullet that named tenter's landlock layer now describes state `n/a`;
  confirm the new wording matches the removal of the Landlock leniency from `checkStart`.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
