# Area hubs: one start verb, a host-shell switch and an idle-file warning

With `area.enabled` on, a hub was harder to run than one without an area in three ways.
`lym beam start` from a host shell refused and pointed to `lym area start` and `lym reed attach`.
`lym config area` was refused from a host shell over a stopped area hub, so turning the area off meant starting it first or deleting the area file by hand.
A hub with an area file whose switch was off ran with no area, and nothing said so.
This change fixes all three.

## One start verb

From a host shell over a hub whose area is on, `lym beam start` now starts the area as `lym area start` does and runs the bring-up inside it.

- The area guard exempts `beam start`.
  `areacli.BeamStartFromHost` takes the path before any hub read.
  It refuses from inside another area, and over a hub whose area file is gone or whose switch is off while a process of its area lives, with the guard's own refusal.
- The supervisor serves a new verb, `beam-start`.
  It checks that the worktree is directly under the hub root, builds `lym beam start` with the slug, `--all` or neither, and has the launcher start it with no wait.
  The launcher writes that process's standard output to `beam-start-<worktree>.json` in the hub's area directory, opened with no symbolic link followed.
  The supervisor answers with the pid at once.
- The host waits for that pid to end: it looks after one second and backs off to four.
  It then reads the envelope from the output file with `OpenRegularBeneath`, prints it and exits 0 or 1 from its `ok` field.
- The refusal of a tmux server boot outside the area now names `lym beam start`, then `lym reed attach`.

### Design decisions

- The supervisor does not wait on the bring-up.
  The launcher answers its requests one at a time with a two-minute deadline.
  A bring-up that launches the orch can take that long, and while it ran every other boot would be held up.
  Past the deadline the launcher would be marked dead.
  So the start runs detached, and the host does the waiting.
- The output file is how the host shell shows the same outcome as a start with no area.
  The alternative was to print only the pid, which leaves the outcome in a log and the orch's pane.
- Any process inside the area can call `beam-start`.
  It runs only what a pane of the area can already run, and it refuses a slug that would read as a flag.
- The hidden `--no-prime-claim` flag is not passed on to the run inside the area.

## The area switch from a host shell

`IsExemptCommand` and `RootCheck` now also take the command's positional arguments.
An exemption can require a first argument, so `lym config area` runs over an area hub from a host shell, while `lym config` of every other module is still refused.
The `cmd/lym` root passes the arguments it is given.

## A warning when an area file goes unused

When `areaBoot` finds that the switch is off but the hub has an area file, it logs a warning.
The warning names the file and `lym config area --set enabled=true`.
`areaBoot` runs whenever reed is told its geometry, so the warning shows on every reed verb over such a hub, not only at a start.

## Tests

- `TestAreaCLI` (tier 1) turns the switch off and on again from a host shell over the stopped area hub.
  It also checks that `lym config gate` is still refused there.
- `TestArea` (tier 2) runs `lym beam start no-such-beam` from a host shell over the running area.
  The refusal it gets back comes from the run inside the area, relayed through the output file.
- `TestBeamStartArgv` (tier 0) covers the command line a `beam-start` request gets, and the requests it refuses.
- `internal/areacli/beamstart.go` joins the files the wakeup scan checks.
- The warning's wording has no test.

## Merge danger

**Door:** two-way
**Blast radius:** area
