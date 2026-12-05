# One per-hub switch, area.enabled, chooses area or no area

lym now runs a hub with a closed area or without one, and one hub-wide switch chooses between them.
The new hub-wide config module `area` holds one key, `enabled`, off in its template.
`lym config area` shows and sets it like any hub key.

## What changes

- **The area is on only while both hold:** the hub's area file exists in the user's lym config directory, and `area.enabled` is on.
  Before, the area file alone turned the area on.
  A hub with an area file and the switch off now runs as a hub with no area: no refusal from outside, and reed starts tmux itself.
- **A change takes effect at the hub's next start.**
  A hub whose area runs stays an area hub while a scope of its area holds a process, whatever the switch says, until `lym area stop`.
  A write of the `area` module through `lym config` carries a `notice` field saying so.
  `configreg.Module` gains `WriteNotice` for this, and `configcli` puts it in the envelope of a hub-file write.
- **Every verb that boots the hub's tmux server reads the switch** through `hubgeom.ReedGeometry`'s boot:
  inside the area it boots through the supervisor, as before;
  outside the area of an area hub it refuses, naming `lym area start`;
  with the switch on and no area file it now refuses too, naming `lym area init`, so the hub never starts outside an area it asks for.
- **One rule, one place:** `areaengine.AreaOn` and `Proc.IsAreaHub`, which now takes the hub path instead of its key.
  The guard over area hubs, `lym area` verbs, the area registry (`hubregistry`) and the boot all read through them.
- **The switch is read with no symbolic link followed.**
  `areaengine.Enabled` loads the module through `configengine` with `Dirs.OpenLayer` set to `areaengine.OpenRegularBeneath`.
  It reads only when the area file exists, so a walk up the working directory's ancestors reads nothing for a directory with no area file.
  `OpenRegularBeneath` moves from `slackengine` to `areaengine`, its one owner, and Slack calls it there.
- **`lym area init`** refuses a hub that already has an area file, since its switch may now hold it off and the old refusal would no longer catch it.
  Its output names the next steps: turn the switch on, then `lym area start`.
  The refusal of an area verb run where no area hub is found names the switch as well as `lym area init`.

## Design decisions

- From a host shell, an area hub still starts with `lym area start` and `lym reed attach`, not `lym beam start`.
  `beam start` brings up the dobby and the orch in the calling process, which outside the area would run them outside it.
  So the guard keeps refusing it over an area hub, naming `lym area start`, and every server boot goes through the supervisor.
- `lym config area` over an area hub from a host shell is refused by the same guard that refuses every other non-area verb.
  Turning the switch off for such a hub is a write from a pane of the hub's server, or the removal of the area file,
  and the next start after `lym area stop` runs with no area.
- The switch lives in the hub's board config, which processes inside the area can write.
  A switch turned off from inside never lifts the area of a hub that runs:
  the hub stays an area hub until the operator's `lym area stop`, and the next start from a host shell runs with no area.
  The area file in the user's config directory stays out of the area's reach, so the area cannot be turned on with paths of its own choosing.
- `area.enabled` is classified as a guard key, so a local override cannot set it.

## Tests

- `areaengine`: `IsAreaHub` rows for an area file with the switch on, an area file with it off, the switch on with no file, and the existing scope-process rows.
- `areacli`: `TestAreaCLI` refuses `lym area start` until the switch is on, then turns it on through `lym config area` and checks the notice;
  the second `lym area init` refuses with the new message.
  The area boot tests turn the switch on after `lym area init`.
- `hubregistry`, `creelcli`, `hubgeom` and the `cmd/lym` area-hub refusal test turn the switch on beside the area file they write.

## Merge danger

**Door:** two-way
**Blast radius:** area
