# Let a run pause, resume and revive runs on its sandbox hubs

A run session of one hub may now run `lym tender pause`, `resume` and `revive` on any pair, or the whole hub, of a hub its own hub lists in `creel.sandbox_hubs`.
This is the permit that hub-wide config writes and task creation already have through `internal/sandboxhub`.
Before, `refuseCaller` limited an agent to its own pair, so a driver run that drives trials on sandbox hubs had to ask its orch to run each pause and resume for it.
In its own hub a caller's reach is unchanged: an agent acts on its own pair, and a beam's orch on its beam and the pairs under it.

## Changes

- `internal/tendercli/cli.go`: `refuseCaller` takes a sandbox check as well as the beam-chain read.
  The old reach rules move unchanged into `refuseOutsideOwnReach`.
  `refuseCaller` asks the sandbox check only for a call that rule refuses, and then passes it when `sandboxhub.RunMayWrite` reports the hub a sandbox of the caller's hub.
  The check stays a guard against a mistaken call, as `sandboxhub` states for the writes it permits.
- `internal/tenderengine`: `Deps` gains `Shortname`, the hub's own shortname, and `isOrchStrand` now matches only an orch of that hub.
  Without this, a foreign orch with the new reach would count as this hub's orch, and a pause it ran would skip interrupting this hub's own orch.
  A foreign orch's pause now takes the delegated path, as an external caller's does.
  `HubDeps` reads the shortname from the hub's record and passes the empty string for a hub with none, which matches no strand.
- Docs: `docs/overview.md`, `internal/sandboxhub`, `internal/creelconfig` (package doc and the `sandbox_hubs` comment in `template.yaml`) and `internal/tendercli` now list pause, resume and revive among the permitted actions.

## Design decisions

- The sandbox check runs lazily, so a call inside the caller's own reach never reads the machine's hub records.
- A failure to settle the sandbox question refuses the call, naming the cause and the way forward.
  When the beam-chain read failed as well, the refusal names that failure instead, since the reach itself is then unsettled.
- `creel.yaml` stays refused on a sandbox hub, as before; this change adds no write to it.
- Reap is not extended: it keeps its own caller check.

## Tests

`TestPauseAndResume_ApplyTheCallerRules` gains a hub that owns the test hub as a sandbox.
A run of a hub that lists no sandbox is refused a hub-wide resume.
After the listing is written to `creel.sandbox_hubs`, the run's hub-wide `resume`, and its `pause`, `resume` and `revive` of a pair, succeed.
`TestPause` pins that a foreign hub's orch counts as delegated.

Not run by hand: a real pause and resume across two hubs on a machine with live sessions.

## Merge danger

**Door:** two-way
**Blast radius:** tender
