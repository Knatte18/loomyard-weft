# Lens review — Plan-Write

Every lens fork returned a report: coverage, row-validity, forced-edits, guard-reach and way-forward.
Duplicates across lenses are merged into one line, naming each lens that raised it.

- row-validity 1 — BLOCKING — fixed as proposed: card 6's `TestNotifyHalt_CarriesTheRunsAutonomy` case now expects `<shortname>:halt-beam:AUTONOMY` falling back to `<shortname>:halt-beam:orch`, with the dobby lock and tick record under `halt-beam`'s dobby geometry (`internal/orchcli/notifyhalt_integration_test.go:42-43`).
- row-validity 2 — BLOCKING — fixed as proposed: card 10 now names the refused row's later watch lines and the `RunListingPostsARefusedAutonomy` subtest, each now an `[autonomy] run-watch task1:` mail from the module where the value is refused.
- row-validity 3, coverage 7, forced-edits 6 — BLOCKING — fixed differently: the proposal left the shape open.
  Card 10 now deletes `TestHubDobbyDeps_PrimeTickStartsThePrimesPusherAndABeamsTickNone`, whose name and nil-tick check go false, and creates `TestHubDobbyDeps_TicksStartThePrimesPushersAndRunEveryModule`.
  The new test runs on an in-process creel daemon (`startPrimeOrch`) and checks the prime's and the beam's tick write a tick record.
  The wired `Deps.Tick` logs a failed module tick and never fails the dobby tick, since creel's spawn is refused under go test (`internal/creelcli/spawn.go:62`).
  The search for other nil-tick checks found `TestHubDobbyDeps_PrimeTidyShuttle` and `TestHubDobbyDeps_PrimeTickEnsuresRelay` (`internal/beamcli/dobbydeps_integration_test.go:136`, `:416`), and card 10 now edits both.
- coverage 1 — BLOCKING — fixed as proposed: card 10 expects `verdict: operator` for the refused value's run notice, since the `resume` row's unread column is `off` (`internal/stopclass/actions.go`, `ActionResume`), and `orch` at `halts` and `full`.
- guard-reach 1, way-forward 3 — BLOCKING — fixed as proposed: card 9's `Tick` step 1 now has a branch per mailbox message with no `Fallback`.
  A `CREEL` notice runs `settleForwards` and adds no item.
  A reply to a forward whose entry is gone is dropped with a log line and an event.
  Any other message with no `Fallback` goes to the orch `Deps.Orch` resolves.
- way-forward 2, guard-reach 3, coverage 5 — MEDIUM — fixed as proposed: card 9 now dispatches each message inside the `ReadAll` handler, so the read is acknowledged only after every message went out.
  A failed dispatch returns the error, so the read stays unread and remains a fallback candidate.
  A `Sent` list in the relay record skips already-forwarded ids on the re-read, and step 3 marks them.
  Card 4 states that a read rerouted post has always been forwarded.
  Card 9's test gains a mailbox run-post step.
- way-forward 1, guard-reach 2 — MEDIUM — fixed as proposed: card 9 now drops a relay entry whose original the module no longer holds, alongside settled originals, and `relay` treats a not-held refusal like a settled one.
  Any other relay failure leaves the orch's answer unread for the next tick.
- way-forward 4 — MEDIUM — fixed as proposed: card 10's run-watch closure maps `ErrNoOrchStrand` to `(false, nil)`, as `internal/dobbyengine/runwatch.go:316-331` reads no orch strand today.
- way-forward 5, guard-reach 4 — MEDIUM — fixed as proposed: card 7's `Item` gains an optional `Orch` resolver, and card 9's `Hand` uses it before `Deps.Orch`.
  Card 10's triage closure keeps today's own-orch liveness refusal and sets the item's `Orch` to that orch's strand, never a walk.
- row-validity 4 — MEDIUM — fixed as proposed: cards 3, 4, 6 and 9 now have the `AUTONOMY` program read its mailbox once before any strand posts to it.
  Creel knows a receiver only once its program has read (`internal/creelengine/pool.go:268`, `internal/creelengine/verbs.go:474`).
- row-validity 5, coverage 2 — MEDIUM — fixed as proposed: card 9's never-answered and `holder-gone` steps now have `ly:orch` read the forward first, so `isChaseable` and `releaseGoneHolder` can reach it.
- row-validity 6 — MEDIUM — fixed as proposed: card 9 states that a nil `Runs` drops no entry and a nil `Record` records none, and its test supplies `Runs` answering `p`.
- coverage 3 — MEDIUM — fixed as proposed: card 6's `TestNotifyHalt_CarriesTheRunsAutonomy` case adds `NotifyAsker` and `NotifyFrom` rows, which reach the module by their run tag.
- coverage 4 — MEDIUM — fixed as proposed: card 4 extracts `creelcli#daemonOptions`, and its tier0 test `TestDaemonOptions_FallBackAfterTheModulesStaleBound` checks `FallbackAfter` is five minutes.
- coverage 6 — MEDIUM — fixed as proposed: card 9's test adds a `Hand` step whose orch records no strand, and checks the error is `ErrNoOrchStrand`.
- row-validity 7 — LOW — fixed as proposed: card 9 declares the test adapter `plan:internal/autonomyengine_test#storeCreel`.
- row-validity 8 — LOW — fixed as proposed: card 9's test is tier0 and adds about 0.5 seconds.
  The overview's Shared Decisions record the departure from the record's tier1 under `PATTERN-test-speed`, and the budget sums to about 1.4 seconds.
  The parent recorded it as the added entry "autonomyengine module test at tier0".
- row-validity 9 — LOW — fixed as proposed: card 3's `AwaitsReply` and `OpenQuestions` checks become rows of `TestStore_AwaitsReply` and `TestStore_OpenQuestions`.
  The new test narrows to `TestStore_SettleUnanswered`, and the repeated `ReplyWith` row is cut.
- row-validity 10 — LOW — fixed as proposed: card 5's four same-input rows collapse into one row of run `p`, and the per-caller distinction stays with card 6's tests.
- row-validity 11 — LOW — disputed, premise false: the lens itself rules the `Fallback`-storage guard non-critical.
  The coverage rule in this prompt's lens list says a missing test for a branch that is neither critical nor broke before "is no finding", so no defect stands.
- forced-edits 1, forced-edits 2 — LOW — fixed as proposed: card 10 now edits the doc comments of `dobbyengine`'s `Deps`, `RunNoticeDeps`, `KnockOffDeps`, `TriageDeps`, `IntakeDeps`, `ReportDeps` and `RunWatchDeps`, with `internal/dobbyengine/doc.go` under `Uses`.
- forced-edits 3 — LOW — fixed differently: the proposal named `internal/orchcli/notify.go` as a target, which `redundant-file-target` refuses beside card 6's members of that file.
  Card 6's Intent now prescribes the file comment's new sentence instead.
- forced-edits 4 — LOW — disputed, premise false: `internal/orchcli#TestPostAsProgram_PostsOnceThroughTheProgramClient` does not call `PostAsProgram`.
  A grep of its body (`internal/orchcli/notify_test.go:35` onward) matched only the function's own name, so the rule's hub reads never run there.
- forced-edits 5 — LOW — fixed as proposed: card 2 extends `pattern/PATTERN-lym-files.md`'s cache list with the module's tick record, relay record and forward files.
- coverage 8 — LOW — fixed differently: the proposal was to have the parent record the moved test site.
  The plan cannot write the record, so it posted the departure to its parent (creel message 6296).
  The parent recorded it as the added entry "D1 dobby acceptance test lives in beamcli", which the Shared Decision now cites.
- coverage 9 — LOW — fixed as proposed: card 6 moves `hubHoldCheckDeps`' `LimitNotice` onto `orchcli.NotifyRunFrom` with `PostTags{Run: slug}`.
- coverage 10 — LOW — fixed as proposed: card 6's `parentReceiver` takes the run from the slug of the strand `$LYM_STRAND_NAME` names, and falls back to the worktree name only with no strand claim.
- guard-reach 5 — LOW — fixed as proposed: card 5 drops the unreachable signer condition and the `signer` parameter.
  Its Intent states that D3's module-signed case holds because the module posts only through its own client.
- guard-reach 6 — LOW — fixed as proposed: card 2's `StaleAfter` comment states its bound against the dobby's probe interval and idle ceiling.
  A hub with `notice_probe_s` at or past it falls back to the orch as at `off`.
- way-forward 6 — LOW — fixed as proposed: each of card 3's four `SettleUnanswered` refusals names its way forward.
- way-forward 7 — LOW — fixed differently: no change in creel can settle the forward, since the orch holds it and the module only sent it.
  Card 9 now mails the orch one information line when it drops an entry whose original creel moved, saying the forward needs no answer of its own.
- way-forward 8 — LOW — fixed differently: the proposal named no change.
  Card 7 names the forward file by a hash of the item's line and creel id, so a retry rewrites one file, and its test checks a second write leaves one file.
