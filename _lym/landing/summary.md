# A command inside a tent never starts a hub daemon

When no daemon answered, a command an agent ran started a detached one itself:
creel's daemon, the dobby, the board pusher, the run pusher, the farm listener or a background farm start.
Inside a tenter confinement such a process lives in the tent's PID namespace and ends with the agent's session.
A farm listener started there also sits behind the tent's network, where the farm cannot reach it.

## What changes

- Every agent session started inside tenter now carries `LYM_TENTED=1`:
  sessions the shuttle runner starts, and the operator's `lym claude` session.
  `Confinement.Session` asks a start to set the mark, and `tenting.Inside` reads it.
- Inside a tent, the creel daemon and the dobby are refused through `RefuseSpawnOutsideArea`,
  with `lym beam start` from a host shell as the way forward.
- The farm listener is refused at each of its starts.
  `lym gate farm pair` names its own re-run from a host shell, and the other sites name `lym gate farm start`.
  A gate call whose listener is refused prints a line and runs its tiers on this machine.
- A gate call's background farm start is refused when a start is due, so the call logs a warning and goes on.
- The board pusher, the run pusher and the push a fabric commit starts are skipped, and each skip is logged.
  `lym fabric add`, `SpawnStatusPush` and the anchor change then record no spawned push.
- `hubgeom.RefuseHubDaemonFromSession` runs the existing narrowed-session check, then the new `RefuseHubDaemonInTent`.
- `PATTERN-closed-area` now says a process inside a tent starts no hub-wide daemon, and its background records how.

## Design decisions

- lym sets the mark itself, because tenter marks no process it confines.
  The mark is set inside the confinement through `env`, as tenter passes on only the variables its policy keeps.
- Only session launches set the mark; code runs such as gate tiers, card Verify lines or Drift steps are not marked.
- Nothing relays a start request to an unconfined process.
  A creel or farm caller gets a refusal or a warning, and a pusher is left to a later start outside the tent.
- The dobby's tick starts the pushers for the prime, board and landing targets, the parent targets
  and the pairs of the runs it drives.
  A pair outside those keeps commits made inside a tent local until a push of it starts outside a tent.

## Tests

- `TestRefuseHubDaemonInTent` (hubgeom) covers the refusal and its way forward, with and without the mark.
- `TestStart` (runpusher) and `TestSpawnSync_RegistersUnderTheHubOwner` (boardengine) gain rows for a skipped pusher.
- `TestConfinement_Line`, `TestConfinement_Argv` and `TestRunner_StartsSessionsInTenter` pin the mark in launch lines.
- `tmuxkit` clears the mark, so tests that expect a spawn do not inherit it.
- The skip in `SpawnDetachedPush` has no test.

## To check by hand

- On a Linux hub with `shuttle.tenting` on and an approved `_tenter/` policy, stop the creel daemon
  and run `lym creel post` from an agent pane: it should be refused and name `lym beam start`.
- From the same pane, make a board write: no pusher process should start,
  and a running dobby should push the board at its next tick.
- The push a fabric commit starts (`SpawnDetachedPush` in `internal/fabricengine/spawn.go`) is now skipped in a tent.
  Check that leaving the commits of a pair the dobby's tick does not reach unpushed is acceptable.
- The farm refusals (`RefuseHubDaemonInTent` and its callers in `internal/gatecli`) must name a step that starts the farm.
  Check that `lym gate farm start` from a host shell does so for a refused listener and a refused background start.
- Confirm the `**Blast radius:**` line under `## Merge danger`: a radius of shuttle alone would be too narrow,
  since the diff also changes what creel, the dobby, the gate's farm, the pushers and fabric do inside a tent.
- Some reports still claim a spawned push inside a tent, though none starts:
  the `push_spawned` mutations of `lym fabric sync` (`internal/fabriccli/weft_verbs.go`),
  and the `push_spawned` field of `lym batten cancel`, `lym batten cleanup` and `lym cleanup`.
- Whether a gate tier run from a marked session inherits `LYM_TENTED` depends on the tenter policy's kept variables,
  which was not checked.
- Detached starts other than those named above, such as the Slack relay or the board server,
  were not each checked for reachability from a tent.

## Merge danger

**Door:** two-way
**Blast radius:** hub
