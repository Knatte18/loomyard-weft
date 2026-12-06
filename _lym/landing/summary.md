# Start no hub-wide daemon from an area session narrowed to its pair

Inside a closed area, a task session narrows its Landlock domain to its own pair through `lym area session`, and every process it starts inherits that domain.
A hub-wide daemon started from there would serve the whole hub from one pair's folders, reaching neither the other pairs nor the hub's tmux socket.
The creel and dobby daemons already refused to start from such a session.
This change closes the remaining starts and makes `lym loom peers` say why it reads no peer there.

## What changes

- `hubgeom.NarrowedSession` reports whether the process belongs to a narrowed session, read from `LYM_AREA_NARROWED`.
  It also answers the slug of the session's pair, from the strand name in `LYM_STRAND_NAME`.
- `hubgeom.RefuseHubDaemonFromNarrowedSession` is the one refusal, naming the daemon and the way forward: start it from a session that keeps the area's domain.
  `RefuseSpawnOutsideArea` (creel, dobby) now runs it in place of its own inline check.
- The farm listener's start (`internal/gatecli/pair.go`, `startFarmListener`) runs the refusal first.
  A gate call that cannot start the listener already prints the cause and runs its tiers on this machine, so a narrowed session's gate call still runs.
  `lym gate farm pair` and `lym gate farm start` refuse with the way forward.
- `runpusher.Start` and `StartIfAhead` start, from a narrowed session, only the pusher of the session's own pair.
  The board, landing, prime and other pairs' pushers are left to the dobby's tick, which restarts every hub target that is ahead.
- `lym loom peers` from a narrowed session lists each peer with one `unreadable` reason naming the narrowing and the way forward, instead of a permission error per part.
  `lym loom peers show` refuses with the same reason.
- `PATTERN.md`'s closed-area entry adds that a narrowed task session starts no hub-wide daemon.

## Design decisions

- **Refuse rather than start through the supervisor.**
  The supervisor's launcher could start these daemons in the hub's domain, as its boot verb starts the tmux server.
  That needs a new supervisor verb with a closed set of daemons, a way to hand back the creel daemon's exit for its lost-race check, and the listener's log.
  The refusal reuses the check creel and dobby already ran, and every daemon it covers has a starter outside the narrowed session:
  the prime's and orch's sessions for creel, dobby and the farm listener, and the dobby's tick for pushers.
- **A narrowed session keeps its own pair's pusher.**
  That pusher needs only the pair's records worktree, the Bolt checkout and their git directories, which the narrowed domain grants.
- **The session's pair comes from its strand name**, the same name `lym area session` decides the narrowing from, so no working-directory read is added.
  A name that does not parse counts as narrowed with no pair, so such a session starts no pusher at all.

## Tests

- `internal/hubgeom/areaboot_test.go` pins `NarrowedSession` and the refusal for no mark, a task session and a strand name that does not parse.
- `internal/runpusher/start_test.go` adds rows to `TestStart`: a narrowed session starts its own pair's pusher, and reads nothing for another pair, the board or the prime.

## To check by hand

- No test drives a live area. In one, start a gate call from a task session while no farm listener runs.
  Confirm the call prints the refusal and runs its tiers locally, and that the prime's session then starts the listener.

## Merge danger

**Door:** two-way
**Blast radius:** area
