# Card 3 — creel-program-held-questions

**Create:**
- `plan:internal/creelengine#VerbSettleUnanswered` -> `const VerbSettleUnanswered = "settle-unanswered"`
- `plan:internal/creelengine#UnansweredHolderSettled` -> `const UnansweredHolderSettled = "holder-settled"`
- `plan:internal/creelengine#Store.SettleUnanswered` -> `func (s *Store) SettleUnanswered(sender Sender, id int64) error`
- `plan:internal/creelcli#GoClient.Ask` -> `func (c *GoClient) Ask(receiver, body string, tags creelengine.PostTags) (int64, error)`
- `plan:internal/creelcli#GoClient.Reply` -> `func (c *GoClient) Reply(id int64, text string) (int64, error)`
- `plan:internal/creelcli#GoClient.SettleUnanswered` -> `func (c *GoClient) SettleUnanswered(id int64) error`
- `plan:internal/creelengine_test#TestStore_SettleUnanswered` -> `func TestStore_SettleUnanswered(t *testing.T)`

**Edit:**
- `internal/creelengine#PostTags`
- `internal/creelengine#Message`
- `internal/creelengine#record`
- `internal/creelengine#Request`
- `internal/creelengine#isOpenQuestion`
- `internal/creelengine#Store.AwaitsReply`
- `internal/creelengine#Store.OpenQuestions`
- `internal/creelengine#Store.noticeUnansweredLocked`
- `internal/creelengine#Store.storePost`
- `internal/creelengine#pool.applyPosted`
- `internal/creelengine#pool.applyCarried`
- `internal/creelengine#pool.carryRecords`
- `internal/creelengine#daemon.dispatch`
- `internal/creelengine_test#TestStore_AwaitsReply`
- `internal/creelengine_test#TestStore_OpenQuestions`
- `internal/creelengine_test#TestDaemon_Protocol`
- `internal/creelengine/doc.go`
- `internal/creelcli#GoClient.PostTagged`
- `cmd/lym#fileLengthRatchet`

**Move:**
- `internal/creelengine#Store.Forward`
- `internal/creelengine#LogFilter`
- `internal/creelengine#Store.Log`
- `internal/creelengine#LogEntry`
- `internal/creelengine#LogEntry.TypesInject`

**Extends:**
- `internal/creelcli/doc.go`

**Intent:** Let a question the autonomy module's program holds keep its asker's open question, turn end and knock-off reading, and let a program settle such a question unanswered (D3).

`PostTags` gains `Fallback`: the orch strand a post rerouted to an autonomy module would have reached, which creel's fallback sweep (card 4) moves it to.
`record`, `Message` and the carried snapshot keep it as they keep `Topic` and `Run`:
`Store.storePost` writes it on the posted record, `pool.applyPosted` and `pool.applyCarried` fold it, and `pool.carryRecords` carries it.
`Request` gains a `Fallback` field, which `daemon.dispatch`'s post case copies into the post's tags beside `Topic` and `Run`.
Creel stores a `Fallback` only when it names a strand (`isStrandName`) and the post's receiver is a program; otherwise the post is stored without it.
Bound: a fallback only moves mail a program holds to a strand the poster could have mailed directly, so it grants a poster nothing.

`isOpenQuestion` also counts a question a program holds when it carries a `Fallback`, which only a reroute sets.
So `Store.AwaitsReply`, `Store.OpenQuestions` and the asker-gone settle of the sweep, which read it, see a rerouted question as its asker's open question.
The doc comments of `Store.AwaitsReply` and `Store.OpenQuestions` say that each counts or lists a question a program holds when the question carries a `Fallback`,
and still leaves out every other question a program holds.
`isChaseable` stays as it is, so creel never chases the original a program holds.

`Store.SettleUnanswered` lets a program settle unanswered a question it holds.
Each refusal names its way forward:
- a sender that is not a program: a strand answers with `lym creel post --reply <id>`;
- an id that names no message: read the hub's mail with `lym creel log`;
- a message the sender does not hold: its holder settles it, and `lym creel log --id <id>` names that holder;
- a message that is no open question: it is already settled, and nothing is left to do.
It settles through `settleUnansweredLocked` with the reason `UnansweredHolderSettled`, so the asker's wait and turn-end hold end as creel's own settle ends them.
`Store.noticeUnansweredLocked` gives that reason its own why text, `was settled unanswered by its holder`, in place of the chase count, which a holder's settle never ran.
`daemon.dispatch` serves `VerbSettleUnanswered` with the request's `ID`.

`internal/creelengine/verbs.go` and `internal/creelengine/fold.go` sit at their `PATTERN-file-length` ratchet entries, which a listed file may never pass.
So the growth this card adds to them is offset by moves:
`Store.Forward` moves from `verbs.go` to a new `internal/creelengine/forward.go`,
and the log's view, `LogFilter` and `Store.Log` from `verbs.go` with `LogEntry` and `LogEntry.TypesInject` from `fold.go`, moves to a new `internal/creelengine/log.go`.
`Store.SettleUnanswered` goes in `internal/creelengine/chase.go` beside `settleUnansweredLocked`, never in `verbs.go`.
`fileLengthRatchet` takes each file's count after this card: `verbs.go`'s entry is lowered to its final count,
and `fold.go`'s entry is removed, since the move brings that file under the 1000-line cap and the guard refuses an entry for a file at or under it.

`GoClient.PostTagged` passes `tags.Fallback`.
`GoClient.Ask` posts like `PostTagged` with `ExpectReply` set, so a forward of a question is chased.
`GoClient.Reply` replies to message `id` with `VerbReply` and answers the reply's id, and `GoClient.SettleUnanswered` calls the new verb.
`creelengine/doc.go`'s Reply discipline and its verb list say that a rerouted question a program holds counts as open, and name the new verb and reason;
`creelcli/doc.go` gains the three client methods.

Tests, all tier0, about 0.3 seconds added to one tier0 run together.
In every setup below, the program `ly:AUTONOMY` reads its mailbox once before any strand posts to it, since creel takes a program as a receiver only once it has read.
- `TestStore_AwaitsReply` gains two rows: a strand's question to `ly:AUTONOMY` carrying a `Fallback` that names an orch strand awaits a reply while the program holds and reads it;
  the same question with no `Fallback` does not.
- `TestStore_OpenQuestions` gains one row: that rerouted question is listed by its id.
- `TestStore_SettleUnanswered` is new, in package `creelengine_test`, over the package's `env`:
  the program settles the rerouted question; `AwaitsReply` turns false, `OpenQuestions` no longer lists it, the log's unanswered entry carries `holder-settled`,
  and the asker's notice holds `was settled unanswered by its holder`.
  Its rows then reach the four refusals: a strand caller, an id no message holds, a program settling an id another program holds, and a second settle of the same id.
- `TestDaemon_Protocol` gains one subtest: `settle-unanswered` is served to a program client over the socket.

**ImpactSummary:** Creel's open-question predicate widens to rerouted program-held questions only; one new verb with its own unanswered notice text and three client methods; its readers (AwaitsReply, OpenQuestions, the sweep's asker-gone settle) change for those posts alone; `Store.Forward` and the log view move out of `verbs.go` and `fold.go` into two new files, and the file-length ratchet follows.
