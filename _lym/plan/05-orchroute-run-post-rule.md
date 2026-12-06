# Card 5 — orchroute-run-post-rule

**Create:**
- `plan:internal/orchroute#Receiver` -> `type Receiver struct`
- `plan:internal/orchroute#RunPostReceiver` -> `func RunPostReceiver(location *lymcwd.Location, run string, orch Receiver, now time.Time) Receiver`
- `plan:internal/orchroute#TestRunPostReceiver` -> `func TestRunPostReceiver(t *testing.T)`

**Edit:**
- `internal/orchroute/doc.go`

**Uses:**
- `plan:internal/stopclass#ActionAutonomyRoute`
- `plan:internal/autonomyengine#Sender`
- `plan:internal/autonomyengine#PathsAt`
- `plan:internal/autonomyengine#ReadTick`
- `plan:internal/autonomyengine#WriteTick`
- `plan:internal/autonomyengine#TickRecord.FreshAt`
- `internal/dobbyengine#Live`
- `internal/orchroute#TestAsker`

**Intent:** Add D3's one rule over every resolution of an orch for a run's post: `RunPostReceiver`.
The walk callers keep resolving the orch as today; card 6 applies this rule to the receiver they resolve.

`Receiver` holds a post's receiver `Name`, whether an orch strand was `Recorded`, and the `Fallback` orch strand a rerouted post would have reached, empty when the post is not rerouted.
`RunPostReceiver` takes `orch`, the receiver the walk resolved, and answers it unchanged unless every one of these holds, in this order:
1. `orch.Recorded` is true, so a rerouted post always has a strand to fall back to;
2. `run` is not empty and names neither the prime nor a beam (`fabricengine.PrimeName`, and `fabricengine.ReadOriginFor`'s `Beam`), so a beam's or the prime's own post goes to the orch;
3. the run's parent worktree, as `hubgeom.ParentOf` reads it, is the prime or a beam, never another run's pair;
4. `stopclass.Decide(stopclass.ActionAutonomyRoute, level, read)` answers `VerdictLym` for the level `hubgeom.AutonomyQuietly` reads with the run's slug;
5. the parent worktree's dobby is live, as `dobbyengine.Live` reads its lock over `hubgeom.DobbyGeometry`;
6. the module's tick record under the parent worktree's anchor (`autonomyengine.ReadTick` over `PathsAt`) is found and `FreshAt(now)`.
Then it answers `Receiver{Name: autonomyengine.Sender(shortname, beamSlug), Recorded: true, Fallback: orch.Name}`, beamSlug empty for the prime.
The rule compares no level: the route's verdict comes from `stopclass.Decide`.
A failed read of the level reads as unread, whose `autonomy-route` column is `full`, so the rule routes to the module, which reads each item's own row at its unread column.
A failed read of the dobby lock or the tick record answers the orch, never an error, so a broken module never blocks a run's post.
A failure of `fabricengine.PrimeName`, `fabricengine.ReadOriginFor`, `hubgeom.ParentOf` or `hubgeom.DobbyGeometry`, such as a parent beam with no worktree directory on this machine,
answers `orch` unchanged in the same way, with one `logger.Debug` line naming the run and the cause.
So the rule never fails, and it returns no error: each post it applies to fails only as it fails today.

D3 sends a post signed as an autonomy module to the orch.
The rule needs no branch for it: the module posts only through its own creel client to a receiver it names (card 9), and no path that applies the rule posts as the module.

The tick record stands for "the module's program has read": the module writes it only after a mailbox read that succeeded,
and creel journals a program's first read, so a program that wrote a fresh record is a receiver (see the overview's Shared Decisions).
Bound: the rule changes the receiver only, never the sender's identity or a caller check;
`Destination`'s other callers, such as `lym loom decision add --by parent`'s parent check, never apply it.

`doc.go` gains a paragraph on the rule: what it reroutes, when, and that a stale or dead module leaves posts with the orch.

`TestRunPostReceiver` is tier1, in package `orchroute`, beside `TestAsker` and built the same way:
a `hubforge` hub with the beams `b` and `nb`, the pair `m` whose parent is `b`, the pair `n` whose parent is `nb`, the pair `p` under the prime, and the pair `c` whose parent is the pair `p`.
The test holds a dobby's lock with `lock.TryAcquireWriteLock` on the lock path `hubgeom.DobbyGeometry` gives, writes the tick record with `autonomyengine.WriteTick`, and writes the run's `beam.autonomy` in its `beam.yaml`.
Its one table covers, each row naming the expected receiver and fallback as literals:
- the run `p` at `halts`, at `full` and at a refused level resolves to `ly:AUTONOMY`, falling back to `ly:orch`;
- `m`, a beam's run, resolves to `ly:b:AUTONOMY`, falling back to `ly:b:orch`;
- `p` at `off`, with the prime's dobby lock free, with the tick record stale or absent, with `run` naming the beam `b` or the prime, and `c`, whose parent is a run, each resolve to the orch with no fallback;
- the pair `n`, whose parent beam `nb` has its worktree directory removed after the hub is built, resolves to the orch with no fallback;
- an orch with no strand recorded answers not recorded.
Which caller posts the run's notice is card 6's to test.

**ImpactSummary:** One new rule function and one new type in `orchroute`, with a paragraph in its `doc.go`; no existing function changes, and nothing calls the rule until card 6.
