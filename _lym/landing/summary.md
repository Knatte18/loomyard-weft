# Narrowed area sessions start no hub-wide daemon

A session inside an area narrows below the hub's Landlock domain to its own pair, and every process it starts inherits that domain.
A hub-wide daemon such a session started on demand would serve the whole hub from one pair's folders.
The creel daemon could then reach neither other pairs nor the hub's tmux socket, so delivery to every pane would fail until the hub restarted.
The same holds for the farm listener and for a pusher of another pair.
This change makes a narrowed session refuse those starts, or skip them for the dobby's tick, and name the way forward.

## What changes

- `internal/hubgeom` gains `NarrowedSession`, which tells whether the process belongs to a narrowed session and answers the pair's slug from the strand name.
  It also gains `RefuseHubDaemonFromNarrowedSession`, which refuses with a way forward naming a session that keeps the area's domain.
  `RefuseSpawnOutsideArea` now runs that check first, replacing its own inline narrowed-session refusal, so the creel and dobby daemon spawns refuse as before.
- `internal/gatecli`: `gate farm pair` and the listener start refuse from a narrowed session.
  `gate farm start` refuses only when no listener is live, since a live one needs no start.
- `internal/runpusher`: a narrowed session starts only its own pair's pusher and the board's.
  Every other target is left to the dobby's next tick.
- `internal/tendercli` and `internal/tenderengine`: a lift from a narrowed session skips the push of another pair and of the prime's records.
  It also skips another pair's owed-commit read, which would read git state outside the domain.
  A push seam returns the new `tenderengine.ErrSpawnSkipped` when it starts none on purpose, and a lift lists that neither as spawned nor as failed.
- `internal/loomcli`: `lym loom peers` from a narrowed session lists each peer as unreadable with one reason that names the way forward, instead of failing per read.
  `peers show` refuses with that reason.
- `PATTERN.md`, `pattern/PATTERN-pair-remote.md`, `docs/overview.md` and the package docs state the rule.

## Design decisions

- Refuse where a start would fail for every pane, and skip where another process can do the work.
  A creel, dobby or farm listener start has no other starter in the session's reach, so it refuses.
  A pusher has the dobby's tick as a fallback, so it is skipped silently.
- The board's pusher still starts from a narrowed session because it needs only the Bolt checkout, which the domain grants whole.
- The narrowed marker is the environment variable `areaengine.SessionNarrowedEnv`, as before.
  A narrowed session whose strand name does not parse counts as narrowed with an empty slug, so it starts no pair's pusher.

## To check by hand

- No narrowed session was run end to end against a live area.
  Run `lym creel post`, `lym gate farm start` and `lym loom peers` from a `lym area session` shell and confirm each refuses or reports as above.
- The board pusher is documented as started from a narrowed session, but a start path other than `internal/runpusher` and the tender push seams may not follow that.
  Check the other spawn sites of a board pusher for the same rule.
- `gate farm start` refuses from a narrowed session only when no listener is live.
  The live-listener read runs before the refusal, so a read failure refuses there too; check that this is the wanted order.
- A lift from a narrowed session skips another pair's owed read and push.
  The skip is pinned by tests in `internal/tendercli` and `internal/tenderengine`; check it also covers the paths a resume takes.

## Merge danger

The shared check lives in `internal/hubgeom`, but a mistake in it changes what narrowed sessions can start or read.
That reaches `internal/gatecli`, `internal/runpusher`, `internal/tendercli`, `internal/tenderengine` and `internal/loomcli`.

**Door:** two-way
**Blast radius:** sessions
