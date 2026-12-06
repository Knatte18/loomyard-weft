# Card 4 — creel-fallback-sweep

**Create:**
- `plan:internal/creelengine#VerbMarkHeld` -> `const VerbMarkHeld = "mark-held"`
- `plan:internal/creelengine#eventMarked` -> `const eventMarked = "marked"`
- `plan:internal/creelengine#eventFellBack` -> `const eventFellBack = "fell-back"`
- `plan:internal/creelengine#Store.MarkHeld` -> `func (s *Store) MarkHeld(sender Sender, ids []int64) error`
- `plan:internal/creelengine#Store.SetFallbackAfter` -> `func (s *Store) SetFallbackAfter(after time.Duration)`
- `plan:internal/creelengine#Store.fallBackLocked` -> `func (s *Store) fallBackLocked(now time.Time) bool`
- `plan:internal/creelengine#pool.applyMarked` -> `func (p *pool) applyMarked(rec record)`
- `plan:internal/creelengine#pool.applyFellBack` -> `func (p *pool) applyFellBack(rec record)`
- `plan:internal/creelcli#GoClient.MarkHeld` -> `func (c *GoClient) MarkHeld(ids []int64) error`
- `plan:internal/creelcli#daemonOptions` -> `func daemonOptions(geometry creelengine.Geometry, hubPath, tempRoot, hubKey string) creelengine.Options`
- `plan:internal/creelengine_test#TestScheduler_FallbackMovesAStaleProgramHeldPost` -> `func TestScheduler_FallbackMovesAStaleProgramHeldPost(t *testing.T)`
- `plan:internal/creelcli#TestDaemonOptions_FallBackAfterTheModulesStaleBound` -> `func TestDaemonOptions_FallBackAfterTheModulesStaleBound(t *testing.T)`

**Edit:**
- `internal/creelengine#Options`
- `internal/creelengine#Run`
- `internal/creelengine#Message`
- `internal/creelengine#Request`
- `internal/creelengine#pool.apply`
- `internal/creelengine#pool.carryRecords`
- `internal/creelengine#Scheduler.sweepOnce`
- `internal/creelengine#Store.sweepNeeded`
- `internal/creelengine#daemon.dispatch`
- `internal/creelengine_test#TestDaemon_Protocol`
- `internal/creelengine/doc.go`
- `internal/creelcli#serveDaemon`

**Extends:**
- `internal/creelcli/doc.go`

**Uses:**
- `plan:internal/autonomyengine#StaleAfter`

**Intent:** Move a rerouted post to the orch strand it would have reached once the module holding it stops tending it (D3's Bound), so a dead, stale or stuck module falls back to the orch as at `off`.

`Store.MarkHeld` lets a program mark posts it holds:
it refuses a sender that is not a program, naming the way forward that only a program marks the mail it holds,
and skips with no error an id the sender does not hold, since a post may have moved or settled since the module read its list.
Each marked id gets an `eventMarked` record with that id in `ID`, and `pool.apply` folds it through `pool.applyMarked` into a new `Message` field, `Marked`, the time of the post's last mark.
`Request` gains an `IDs` list, which `daemon.dispatch` hands to `MarkHeld` for `VerbMarkHeld`.

A fallback candidate is a post a program holds that carries a `Fallback` and still stands open:
unread, or an open question as `isOpenQuestion` reads it.
A run post the module took is read only once it is forwarded (card 9 acknowledges a mailbox read only after every item in it went out),
so a candidate covers every rerouted post the module has neither forwarded, relayed a reply to nor settled.
`Store.fallBackLocked` moves each candidate whose `Marked`, or its `Posted` time with no mark, is `FallbackAfter` or more before `now`:
it journals `eventFellBack` with the post's id in `ID`, so `Store.Log` filtered by that id shows the move;
`pool.apply` folds it through `pool.applyFellBack` by making the `Fallback` strand the holder, the post unread, and the program a step on its `Path`,
then delivers it as forwarded mail is delivered.
A moved question is held by a strand, so creel chases it and the orch's reply goes to the asker directly.
`pool.carryRecords` carries `Marked`.
`Scheduler.sweepOnce` runs `fallBackLocked` on the injected clock, and `Store.sweepNeeded` reads true while a candidate stands, so the sweep loop keeps waking for it.
`Store.SetFallbackAfter` sets the bound; zero, the default, moves nothing.
`Options` gains `FallbackAfter`, which `Run` hands to the store.
`creelcli`'s `serveDaemon` builds its options through the new `daemonOptions`, which sets `FallbackAfter` to `autonomyengine.StaleAfter` beside the fields it sets today.
Bound: the sweep moves only posts that carry a `Fallback`, which only a reroute sets (card 3), and only to the strand that post would have reached.

`Store.MarkHeld`, `Store.SetFallbackAfter`, `Store.fallBackLocked`, `pool.applyMarked` and `pool.applyFellBack` go in a new `internal/creelengine/fallback.go`, never in `verbs.go` or `fold.go`.
`verbs.go` keeps its `PATTERN-file-length` ratchet entry, which this card never passes, since it adds nothing there;
`fold.go`, which card 3 brought under the 1000-line cap and out of the ratchet, gains only the `Marked` field, two `pool.apply` cases and one carried field, and stays at or under the cap.

`GoClient.MarkHeld` calls the verb.
`creelengine/doc.go` describes the mark and the fallback sweep, and `creelcli/doc.go` gains the client method.

Tests:
`TestScheduler_FallbackMovesAStaleProgramHeldPost` is tier0 (about 0.4 seconds added to one tier0 run).
With `FallbackAfter` set and the fake clock, the program `ly:AUTONOMY` reads its mailbox once so creel takes it as a receiver.
Posts then go to it with a `Fallback` naming a live orch strand, and the test checks each by its holder after the clock advances:
- a plain post the program never reads moves to the orch strand, unread, once `FallbackAfter` has passed since its arrival;
- a question the program reads and marks on every step stays with the program, and once the marks stop for `FallbackAfter` it moves to the orch strand, unread, and is chased once the orch reads it;
- a plain post the program has read is no candidate and stays;
- a post with no `Fallback` that the program holds unread never moves.
`TestDaemon_Protocol` gains one subtest: `mark-held` is served to a program client and refused to a strand.
`TestDaemonOptions_FallBackAfterTheModulesStaleBound` is tier0, in package `creelcli`, under 0.01 seconds added to one tier0 run:
it builds `daemonOptions` over a temp hub path and checks `FallbackAfter` is five minutes, so a dropped wiring leaves no module without its fallback.

**ImpactSummary:** One new verb, one new journal event and one sweep step in creel, touching only posts that carry a Fallback; serveDaemon's options move into one builder with one new field.
