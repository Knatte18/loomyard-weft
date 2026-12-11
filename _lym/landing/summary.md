# A command inside a tent never starts a hub daemon

When no daemon answered, a command an agent ran started a detached hub daemon itself:
creel's daemon, the dobby, the board pusher, the run pusher, the farm listener or a background farm start.
Inside a tenter confinement that daemon lives in the tent's PID namespace and ends with the agent's session.
A farm listener started there also sits behind the tent's network, where the farm cannot reach it.

## What changes

- Every agent session started inside tenter carries `LYM_TENTED=1` inside the confinement:
  sessions the runner starts, and the operator's `lym claude` session.
  `tenting.Inside` reads the mark.
  `Confinement.Session` asks a start to set it, and only those two session launches set it.
- Inside a tent:
  - the creel daemon and the dobby are refused through `RefuseSpawnOutsideArea`;
  - the farm listener is refused at each of its starts (`lym gate farm pair`, `lym gate farm start` with no live listener, and a gate call);
  - each refusal names `lym beam start` from a host shell as the way forward;
  - a gate call's background farm start is refused, so the call logs a warning and goes on;
    a refused listener already makes the call print a line and run its tiers on this machine.
  - the board and run pushers start none and read nothing.
    The dobby's tick, which already restarts the prime, board, landing and pair targets, starts them unconfined.
- `hubgeom.RefuseHubDaemonFromSession` runs the existing narrowed-session check, then the new tent check (`RefuseHubDaemonInTent`).
  The farm listener sites and `RefuseSpawnOutsideArea` call it.
- `PATTERN-closed-area` now says a process inside a tent starts no hub-wide daemon, and its background records how.

## Design decisions

- lym sets the mark itself, because tenter marks no process it confines.
  Its only test for confinement is a kernel probe, and lym holds no Landlock code.
- Only session launches are marked, not code runs such as gate tiers, card Verify lines or Drift steps.
  Those runs share the session's policy, but their tests start real `lym creel daemon` processes from built binaries.
  A mark there would make those tests refuse their own daemons.
- The mark is set inside the confinement through `env`, as tenter passes on only the variables its policy keeps.
- The refusal is used everywhere, with no relay to an unconfined process.
  The dobby already restarts every pusher target on its tick, so a pusher left unstarted costs only a delay.
  A creel or farm caller gets a refusal with its way forward.
- The detached pusher that a fabric commit starts (`fabricengine.SpawnDetachedPush`) is not covered.
  It is a further spawn of the same kind, and a follow-up note records it.

## Tests

- `TestRefuseHubDaemonInTent` (hubgeom) checks two things.
  With the mark set, `RefuseHubDaemonFromSession` and `RefuseSpawnOutsideArea` refuse and name the way forward.
  Without the mark, neither refuses.
- `TestStart` (runpusher) gains rows: inside a tent, neither a pair's nor the board's pusher starts or reads anything.
- `TestSpawnSync_RegistersUnderTheHubOwner` (boardengine) gains a row: inside a tent, no child starts.
- `TestConfinement_Line`, `TestConfinement_Argv` and `TestRunner_StartsSessionsInTenter` pin the mark in session launch lines.

## To check by hand

On a Linux hub with `shuttle.tenting` on and an approved `_tenter/` policy, stop the creel daemon.
Then run `lym creel post` from an agent pane: it is refused and names `lym beam start`.
Next, make a board write from the pane: no pusher process starts, and the dobby's next tick pushes the board.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
