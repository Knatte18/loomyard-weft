# Card 9 — autonomy-module

**Create:**
- `plan:internal/autonomyengine#Creel` -> `type Creel interface`
- `plan:internal/autonomyengine#Deps` -> `type Deps struct`
- `plan:internal/autonomyengine#Module` -> `type Module struct`
- `plan:internal/autonomyengine#New` -> `func New(deps Deps) *Module`
- `plan:internal/autonomyengine#Module.Hand` -> `func (m *Module) Hand(ctx context.Context, item Item) error`
- `plan:internal/autonomyengine#Module.Tick` -> `func (m *Module) Tick(ctx context.Context, now time.Time) error`
- `plan:internal/autonomyengine#Module.dispatch` -> `func (m *Module) dispatch(ctx context.Context, item Item, orch string) error`
- `plan:internal/autonomyengine#Module.relay` -> `func (m *Module) relay(ctx context.Context, reply creelengine.Message, entry relayEntry) error`
- `plan:internal/autonomyengine#Module.settleForwards` -> `func (m *Module) settleForwards(ctx context.Context) error`
- `plan:internal/autonomyengine#relayRecord` -> `type relayRecord struct`
- `plan:internal/autonomyengine#relayEntry` -> `type relayEntry struct`
- `plan:internal/autonomyengine_test#storeCreel` -> `type storeCreel struct`
- `plan:internal/autonomyengine_test#TestModule_RelaysAQuestionThroughTheOrch` -> `func TestModule_RelaysAQuestionThroughTheOrch(t *testing.T)`

**Edit:**
- `internal/autonomyengine/doc.go`

**Uses:**
- `plan:internal/stopclass#ActionAutonomyRoute`
- `plan:internal/dobbyengine#QuestionChaseID`
- `internal/dobbyengine#ErrNoOrchStrand`
- `plan:internal/creelcli#GoClient.Ask`
- `plan:internal/creelcli#GoClient.Reply`
- `plan:internal/creelcli#GoClient.SettleUnanswered`
- `plan:internal/creelcli#GoClient.MarkHeld`
- `plan:internal/creelengine#Store.SettleUnanswered`
- `plan:internal/creelengine#Store.MarkHeld`
- `internal/creelengine#OpenStore`
- `internal/creelengine#NewScheduler`
- `internal/testkit/stencilkit#SeedInto`

**Intent:** Build the module's dispatch (D1), its mailbox (D2) and its reply relay (D4), driven by `Hand` for the dobby's lines and `Tick` once a dobby tick.

`Creel` is the creel calls the module makes as its program, which `*creelcli.GoClient` satisfies:
`ReadAll`, `PostTagged`, `Ask`, `Reply`, `SettleUnanswered`, `MarkHeld` and `Log`.
`Deps` holds `Creel`; `Sender`, the module's program name; `Orch`, which resolves the dobby's orch strand and whether one is recorded;
`Level`, which reads the level of a run slug, or of the dobby's own worktree for the empty slug, and whether it read;
`Runs`, the slugs of the runs under this dobby, where nil drops no entry for its run; `StencilsDir`; `Paths`; and `Record`, which appends hub events, where nil records none.
`New` builds the module over them and reads nothing.

`Hand` takes one dobby line in process.
It reads the item's level through `Deps.Level` and asks `stopclass.Decide(stopclass.ActionAutonomyRoute, level, read)`.
At `none` it returns `item.Direct(ctx)`: the line goes to the orch as today, by the seam's own post.
At `lym` it dispatches the item to the orch `item.Orch` resolves, else `Deps.Orch`, and returns `dobbyengine.ErrNoOrchStrand` when that orch records no strand, so the knock-off and the piecer's hand-on read the same outcome as today.
A chase line whose `dobbyengine.QuestionChaseID` names an original in the relay record is no new item: `Hand` logs one line and returns nil.

`dispatch` asks `stopclass.Decide` for the item's row from `rowOf` at the item's level, picks the instruction with `instructionOf`, writes the forward file with `writeForward`,
and mails `orch` one line, `[autonomy] <kind> <slug>: <file path>`, within creel's line limit.
The mail carries the item's run tag (its slug for a dobby line) and its topic, so a pair's teardown drops the unread forward and a newer notice of the topic supersedes it;
a question's forward goes through `Ask`, carries no topic, and is recorded in the relay record.
Every action records a hub event: kind `hubevents.KindSettle`, class `hubevents.ClassLymSettle`, the module's sender as actor, the run's slug as entry, what it did and why.

`Tick` runs in this order, each step's failure logged once per episode and the rest still run; it returns the joined failures, which the dobby's wiring logs (card 10):
1. It reads its mailbox with `ReadAll`, handling each message in id order inside the handler, so the read is acknowledged only after every message in it went out:
   - a message from creel's `CREEL` program is a notice about the module's own mail; it is logged and adds no item;
   - a reply whose `ReplyTo` is a forward in the relay record is relayed by `relay`;
   - any other reply is the answer to a forward whose entry is gone; it is dropped with one log line and a hub event;
   - any other message is an item of kind question when it expects a reply, else of kind run post, with the slug from its run tag, else from its sender's strand name.
     It is dispatched to the orch strand its `Fallback` names, under its level read anew, and to the orch `Deps.Orch` resolves when it carries no `Fallback`.
   Each message the handler sends on is recorded in the relay record's `Sent` list before the next one is handled.
   A message whose dispatch fails ends the handler with its error, so the whole read stays unread:
   the next tick reads it again and skips each id `Sent` holds, so no message is forwarded twice, and an unread rerouted post stays a fallback candidate for creel's sweep (card 4).
   Once a read is acknowledged, its ids leave `Sent`.
2. `settleForwards` reads, through `Log` filtered by each forward id, whether creel settled the forward unanswered, after its chases or as `holder-gone`.
   For such a forward it settles the original unanswered with `SettleUnanswered`, mails the orch one information line through `dispatch` naming the question, and removes the entry.
   It drops an entry with one log line and a hub event when its original is already settled, by creel as `asker-gone` or otherwise, or its run is no longer among `Deps.Runs`;
   it then settles the original unanswered if it is still open and the module holds it.
   An entry whose original creel moved to the orch (card 4) is dropped the same way, and the module mails the orch one information line through `dispatch`:
   the question now stands with the orch, and the forward that asked it needs no answer of its own.
3. It marks with `MarkHeld` every original the relay record holds and every id in `Sent`, so creel's fallback sweep leaves them with the module while it ticks.
4. Once the mailbox read succeeded, it writes the tick record with `WriteTick(now)`.

`relay` answers the original with `Reply`, signed as the module, rendering `autonomy-reply` with the orch's name as the author over the orch's answer quoted by `quote`, then removes the entry.
Before `Reply`, it reads `Log` filtered by the original's id, since creel's reply verb does not refuse a settled original.
When the log filtered by the original's id shows an `unanswered` event or a `fell-back` event, or shows no event at all, `relay` drops the reply with one log line and a hub event, and removes the entry.
An `unanswered` event is a settled original;
a `fell-back` event is creel's move of the original to the orch (card 4), after which the module no longer holds it;
no event at all is an original that retention removed from the pool together with its log lines.
No reply other than the relay's own can reach an original the module still holds, since creel takes a reply only from the holder, and the relay removes the entry once it replies.
The relay reads these events and never matches creel's refusals, which are plain error strings with no sentinel to tell them from a transient failure.
Any other failure is a transient one: it ends the read handler with its error, so the orch's answer stays unread and the next tick relays it.
An original that left the pool while its later `marked` lines are still in the log is retried until those lines pass retention as well;
meanwhile each post that reaches the module after that reply is neither forwarded nor in `Sent`, so step 3 never marks it, and creel's fallback sweep moves it to the orch once `FallbackAfter` passes, as at `off`.

`relayRecord` maps each forward id to a `relayEntry` (original id, asker, run, kind) and holds the `Sent` list,
read and written whole through `state.UpdateJSON` at `Paths`' relay path, so a dobby that re-execs or restarts between forward and reply still relays.
An entry is removed once its reply is relayed, its original is settled or the module no longer holds it, so the record does not grow without bound.
Bound: only the instruction is lym's text; the quoted original and the relayed answer are data under it, and the relayed answer carries the orch's authority alone.
The module never compares a level: each verdict comes from `stopclass.Decide`.
`doc.go` describes the dispatch, the mailbox, the relay record and the tick.

`TestModule_RelaysAQuestionThroughTheOrch` is tier0, in package `autonomyengine_test`, about 0.5 seconds added to one tier0 run:
it spawns nothing, so `PATTERN-test-speed`'s lowest fitting tier holds it (see the overview's Shared Decisions).
It drives a real `creelengine` store and scheduler in process, opened with `creelengine.OpenStore` and `NewScheduler` over `creelfake`'s delivery and clock, with the orch strand `ly:orch` and the asker strand `ly:p:implementer` live.
`storeCreel` implements `Creel` over the store as the program `ly:AUTONOMY`.
The level seam answers `halts` for the run `p`, `Runs` answers `p`, and stencils come from `stencilkit.SeedInto`.
In order, it checks:
- a first `Tick` over the empty mailbox writes the tick record, so creel now takes `ly:AUTONOMY` as a receiver;
- the asker's question, posted to `ly:AUTONOMY` expecting a reply with the fallback `ly:orch`, holds `AwaitsReply(asker)` true;
- one `Tick` mails `ly:orch` one line opening `[autonomy] question p:` and naming a file whose first line is `kind: question; verdict: orch` and whose quote holds the question;
- a second `Module` over the same paths, standing for a restart, relays the orch's reply: the asker receives a reply to the original id from `ly:AUTONOMY`, and `AwaitsReply(asker)` turns false;
- a second question whose forward `ly:orch` reads and never answers: once the fake clock passes creel's chases, the next `Tick` settles the original unanswered, `OpenQuestions` no longer lists it and `AwaitsReply` is false;
- a third question whose forward `ly:orch` reads before it leaves the delivery's listing, so creel settles the forward as `holder-gone`, is settled the same way;
- `Hand` with a `[dobby chase]` question line naming the third question's id before it settles adds no forward;
- a run post to `ly:AUTONOMY` with the fallback `ly:orch` and the run tag `p` is forwarded by the next `Tick` as `[autonomy] run-post p:`;
- `Hand` with a run notice while the orch seam answers no strand recorded returns an error `errors.Is` reads as `dobbyengine.ErrNoOrchStrand`;
- `Hand` with a run notice at `off` calls the item's `Direct` and mails nothing.

**ImpactSummary:** New module files in `autonomyengine` only: the dispatch, the mailbox, the relay record and the tick, plus one tier0 test; nothing calls the module until card 10, and no existing code changes.
