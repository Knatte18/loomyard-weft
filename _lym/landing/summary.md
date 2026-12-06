# Start and switch an area hub from a host shell like a hub with no area

Turning `area.enabled` on or off should not take a different set of verbs.
Three places made it so; this change closes each.

## What changes

- **`lym beam start` from a host shell over a hub whose area is on.**
  It used to refuse and name `lym area start` and `lym reed attach`.
  It is now exempt from the area guard on such a hub and runs `BeamStartFromHost` (`internal/areacli/beamstart.go`).
  That starts the area as `lym area start` does, reading nothing under the hub but the area switch,
  then has the supervisor start `lym beam start [slug|--all]` inside the area, in the worktree that holds the working directory.
  The host waits for that process to end, then prints the envelope the inside run left and exits with its result.
  `lym reed attach` then attaches, as before.
- **`lym config area` from a host shell over an area hub.**
  It is exempt from the area guard, so the switch can be flipped while the hub is stopped.
  `ConfigAreaFromHost` (`internal/areacli/configarea.go`) takes a single `--set enabled=true` or `--set enabled=false` and no other flag,
  and refuses every other form with a way forward.
  It rewrites the switch file with no symbolic link followed, keeps any other line in it, and runs no git, so the file stays uncommitted.
- **A hub whose switch is off while it has an area file.**
  `areaBoot` (`internal/hubgeom/areaboot.go`) now logs a warning naming the area file and `lym config area --set enabled=true`,
  once per hub in a process, since the hub runs with none of the confinement its file asks for.
- The refusals that sent the operator to `lym area start` now name `lym beam start`.
- `docs/overview.md`, the package docs and `pattern/PATTERN-daemon-wakeups.md` describe the above.

## Design decisions

- **A new supervisor verb, `beam-start`.**
  The launcher serves one request at a time under a two-minute deadline, and a beam start can outlast both.
  The verb has the launcher start `lym beam start` detached and answers with its pid at once.
  The host side polls that pid, looking at most once a second at first and backing off to four seconds, and treats a recycled pid as the end.
  The exit code and output are the inside run's, so a host shell shows the same outcome with an area as without one.
- **One output file per start.**
  Standard output goes to `beam-start-<worktree>-<run>.json` in the hub's area directory (`BeamStartOutput`),
  so a later start never truncates a file an earlier caller has yet to read.
  The launcher opens it with no link followed and with `O_NONBLOCK`, so a pipe planted at the path cannot hold it.
  The host reads only the last line of at most 1 MiB, since a process inside the area writes the file.
- **One start per worktree at a time.**
  The supervisor refuses a second start in a worktree while the earlier one runs.
- **Narrow request checks.**
  The worktree's canonical parent must be the hub root, a slug may not open with a dash or be combined with `--all`,
  and the verb runs only what a pane of the area could run.
- **The `--all` with slug refusal moved** from `start` to the verb's command, so it holds before the host path as well.
- **Guard shape.**
  `IsExemptCommand` and `RootCheck` now take the invocation's positional arguments,
  so `lym config` is exempt for the `area` module alone, not for every module.
- **An older supervisor** answers a beam start with no output file; the host names the restart,
  `lym area stop` then `lym area start`, as the way forward.

## To check by hand

Nothing here was run against a live area on a Linux host.
The paths to try:

- `lym beam start` from a host shell on a stopped area hub, with a slug, with `--all` and with neither,
  then `lym reed attach`.
- `lym beam start` from a host shell while a start runs in the same worktree, which should refuse.
- `lym config area --set enabled=false` from a host shell on a stopped area hub, then `lym config area --set enabled=true`,
  and a form the host refuses, such as `--set` with another key.
- The warning in the log of a hub with an area file and `area.enabled` off.

## Merge danger

**Door:** two-way
**Blast radius:** area
