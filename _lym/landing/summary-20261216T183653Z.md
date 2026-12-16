# Let a run pause, resume and revive runs on its sandbox hubs

`lym tender pause`, `resume` and `revive` now take the same sandbox permit that hub-wide config writes and task creation already have through `internal/sandboxhub`.
A run session may act on any pair, or the whole hub, of a hub its own hub lists in `creel.sandbox_hubs`.
On its own hub nothing changes: an agent still reaches only its own pair, and a beam's orch its beam and the pairs under it.

Before this, a run driving trials on its sandbox hubs could not pause or resume the runs there,
since the caller rule in `internal/tendercli/cli.go` let an agent act only on its own pair,
so each pause and resume went through a session outside the run.

## What changed

- `refuseCaller` first applies the own-hub reach, now `refuseOutsideOwnReach`.
  Only a call that reach refuses asks the sandbox check, so a call on the caller's own pair never reads the machine record of hubs.
- `refuseCallerIn` fills the sandbox check with `sandboxhub.RunMayWrite` over the hub being acted on,
  so the decision is the one config writes and task creation use: the strand's hub must list this hub, the machine record must hold this hub at this path, and a session never reaches its own hub this way.
- A check that cannot be settled, such as an unreadable machine record or config, refuses the call and names the cause, with the way forward of fixing it or asking the parent session.
- `TestPauseAndResume_ApplyTheCallerRules` gains a section that records an owning hub and the test hub in the machine record.
  A run of the owning hub is refused a hub-wide resume while the owner's `creel.sandbox_hubs` is empty.
  Once the list names the test hub, the same run resumes the whole hub, and pauses, resumes and revives another pair.
- The package docs of `tendercli`, `sandboxhub` and `creelconfig`, the `creel.sandbox_hubs` template comment and `docs/overview.md` state the wider permit.

## Design decisions

- The check stays a guard against a mistaken call, as `sandboxhub` states for the writes it already permits:
  it reads the strand name and nothing else about the session.
- `creel.sandbox_hubs` ships no config reinterpretation.
  The key still means the hubs this hub owns as sandboxes; what a listing grants widens, and a hub that listed a sandbox did so to let its runs drive it.
- The new test section drives the real `sandboxhub` decision over a real machine record and a creel config written through `configengine.Set`, rather than a stand-in answer, so it fails if the permit's rules change under tender.
- `lym tender reap` is unchanged: ending orphaned processes stays with the hub's own orch and an external caller.

## Merge danger

**Door:** two-way
**Blast radius:** tender
