---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/module.go:725
    summary: "A forwarded run post or question from a strand carries no run tag, so a pair's teardown cannot drop its unread forward."
    fix: "In `dispatch`, build the tags as `creelengine.PostTags{Run: item.Tags.Run, Topic: item.Tags.Topic}` and, when `tags.Run` is empty, set it to `item.Slug`, for mailbox items as well as dobby lines; drop the `if item.ID == 0` special case. Add a row or assertion to the module test in `module_test.go` that reads the forward's journal record and asserts its Run is the asker's task slug. A `lym creel post --parent` request sets no Run, so `message.Run` is empty and only `forwardPost` derives the slug from `agentname.TaskSlug`. Unverified: that the post's Run field is unset for every strand-sent post, which only the `creelcli` Request construction shows."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/beamcli/dobbyautonomy.go:99
    summary: "A dobby line handed to the module loses its topic, so a newer run notice or gate-hold notice never supersedes an unread older forward."
    fix: "Give `handRunLine` a `tags func(slug string) creelengine.PostTags` parameter and set `Item.Tags` from it. In `hubDobbyDepsStarting` (`dobbydeps.go`) pass `runNoticeTags` for the `KindRunNotice` wiring and `gateHoldTags` for the `KindGateHold` wiring, both defined in `dobbydeps.go`; pass nil for the chase and run-watch wiring, whose direct posts carry no topic. In `dispatch` use `item.Tags.Topic` as the forward's topic for a non-question item. Add an assertion to `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` that the module's forward of a run notice carries the topic `runNoticeTags` gives it. The direct post of the same line carries `runNoticeTopicPrefix+slug` (`runNoticeTags`), and D4 says the forward carries the original's topic."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/dobbyautonomy.go:82
    summary: "When the first run listing fails, `lastListedRunSlugs` answers nil and `settleForward` reads every run as gone, settling every open forwarded question unanswered."
    fix: "Change `Deps.Runs` in `internal/autonomyengine/module.go` to `func() (slugs []string, known bool)`. Make `lastListedRunSlugs` return `known=false` until a listing has succeeded. In `settleForwards` call it once per tick, and in `settleForward` skip the run-gone check when `known` is false. Update the `Runs` doc comment and the `Deps` literal in `module_test.go`. Add a case to the module test where the lister reports unknown and an open forward survives."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/relay.go:604
    summary: "One message whose handling keeps failing, such as a reply creel refuses, blocks the whole mailbox and the tick record, so the module reads stale and its runs fall back to the orch."
    fix: "In `relay`, when `m.deps.Creel.Reply` fails with a daemon refusal (`creelengine.IsDaemonRefusal`, exported and used in `server_test.go`), log it, call `m.record` with the refusal as the why, call `m.removeForward(reply.ReplyTo)` and return nil. Keep returning any other error, which is transient. Add a tier0 row to the module test where the original is already answered so the second `Reply` is refused, and assert the mailbox is acknowledged and the tick record written. Unverified: that the `GoClient` surfaces such a refusal as a daemon refusal, and whether creel's one-line limit applies to a program's reply."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/stencils/autonomy/autonomy-kind-run-notice.md:2
    summary: "The run-notice rules tell the orch to settle under the level the quoted notice names, but the module strips that stamp from the quote and every verdict frame forbids acting on a level inside it."
    fix: "Reword line 2 to `Settle the halt as your own role text gives it.`, dropping `under the settlement table's column for the level the quoted notice names`. The module already applied the level when it chose the verdict frame, and `stripStamp` in `internal/autonomyengine/forward.go` removes the stamp, so no level is left in the quote to name. Check `autonomy-kind-chase.md` and `autonomy-kind-gate-hold.md` for the same reference."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/autonomy/autonomy-verdict-operator.md:10
    summary: "A kind fragment such as `autonomy-kind-question.md` (`never relay it`) is filled into the operator and held frames, whose instruction is to relay it or to take no step."
    fix: "Add one sentence to `autonomy-verdict-operator.md` and `autonomy-verdict-held.md` right after the rules block: `Where a rule above conflicts with this instruction, this instruction wins.` Then reword the step sentences of `autonomy-kind-question.md` and `autonomy-kind-run-post.md` so none of them says never to relay. D4 says the instruction never names a step the item's row does not give the orch. Unverified: which levels give the design-question and resume rows the `operator` or `held` verdict; the refused-level run-notice case in `dobbynoticestamp_integration_test.go` shows `operator`."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/beamcli/dobbydeps_integration_test.go#TestHubDobbyDeps_PrimeTickEnsuresRelay
    summary: "The diff drops the check that a beam's dobby starts no Slack relay, which no other test holds, and its `Loosened-Check:` trailers name a design fact, not a measurement."
    fix: "Restore the beam half of `TestHubDobbyDeps_PrimeTickEnsuresRelay`: build the beam's deps again, call `beamDeps.Tick` and assert, with the observation the test already uses for the prime's relay start, that no relay is started. A beam's tick now runs the autonomy module, so the dropped `Tick != nil` assertion cannot stay, but the relay half can. Unverified: which observation the test uses for the prime's relay start, since only the removed hunk of the test is in the diff."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/creelengine/fold.go:812
    summary: "The new `Fallback` and `MarkedAt` fields of a carried journal snapshot have no test, so a dropped field would silently lose a post's fallback or mark after a journal rotation."
    fix: "Add a case to the existing carry or replay test in `internal/creelengine` that carries a program-held post with a fallback and a mark, replays the journal, and asserts both survive and that the sweep still moves the post. Unverified: the name of the existing carry test, which the diff does not show."
  - id: F9
    severity: LOW
    class: scope
    origin: lens:code-affected-set
    location: internal/creelcli/cli.go:354
    summary: "The `lym creel post` help text loses three unrelated lines: the `--wait-reply marks it too` clause, the sentence on the Slack relay and an orch's slack button, and the `--reply 12` example."
    fix: "Restore those three lines in the post command's `Long` text and keep only the new sentence on a post from a run going to the autonomy module. No decision asks for the deletions, and `cli.go` is not in the file-length ratchet."
  - id: F10
    severity: LOW
    class: design
    origin: handler
    location: internal/autonomyengine/relay.go:669
    summary: "`settleForward` calls `Deps.Runs` once per forward entry, and the dobby's lister re-lists runs through `battencli.DobbyRuns`, which asks for pushers and reads levels each time."
    fix: "Call `m.deps.Runs()` once in `settleForwards`, and pass the resulting slice to `settleForward`. Combine this with the `known` change of F3."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/fallback.go:326
    summary: "`MarkHeld` appends one journal record per held id per module tick, so a question open for hours adds a record every tick."
    fix: "In `MarkHeld`, skip the append when the message's `Marked` time is younger than a quarter of `s.fallbackAfter`, and keep the append when `fallbackAfter` is zero. Extend `TestScheduler_FallbackMovesAStaleProgramHeldPost` so the marks the test makes still postpone the move."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/creelengine/server_test.go#TestDaemon_Protocol
    summary: "The settle-unanswered row of the daemon protocol test repeats the reason and repeat-refusal assertions of `TestStore_SettleUnanswered`."
    fix: "Cut the row to one successful `VerbSettleUnanswered` call, as the `MarkHeld` row does, and drop its reason and repeat-refusal assertions. `TestStore_SettleUnanswered` in `awaitsreply_test.go` holds both."
  - id: F13
    severity: NIT
    class: consistency
    origin: handler
    location: internal/orchroute/doc.go:20
    summary: "The package doc says the reroute needs three things, but `RunPostReceiver` lists six conditions."
    fix: "Replace `three things` with a derivation: `The reroute needs the conditions RunPostReceiver lists`, then keep the three clauses that follow or drop them."
---

### [MEDIUM] A forwarded post from a strand carries no run tag

**Location:** internal/autonomyengine/module.go:725
**Issue:** `dispatch` copies `item.Tags.Run`, which is empty for a mailbox item whose sender posted with `lym creel post --parent`, since that request sets no Run. The forward then cannot be dropped by `DropRun`, which D4 asks for.

### [MEDIUM] A dobby line handed to the module loses its topic

**Location:** internal/beamcli/dobbyautonomy.go:99
**Issue:** `runNoticeTags` and `gateHoldTags` give the direct post a topic, so a newer notice supersedes an unread one. The `Item` the hand-off builds carries no tags, so the module's forwards pile up unread and the orch reads every stale halt.

### [MEDIUM] A failed first run listing settles every forwarded question

**Location:** internal/beamcli/dobbyautonomy.go:82
**Issue:** `last` starts nil. When the first listing fails, `Runs()` answers an empty slice and `settleForward` reads each entry's run as gone, then settles the original unanswered and drops the orch's later answer.

### [MEDIUM] One failing message blocks the module's mailbox

**Location:** internal/autonomyengine/relay.go:604
**Issue:** `handleMessage` returns the error, `ReadAll` releases the whole read, and `Tick` skips `WriteTick`. A reply whose relay is refused every time keeps the mailbox unread and the tick record stale, so every run of the dobby falls back to the orch as at `off`.

### [MEDIUM] The run-notice rules name a level the quote no longer carries

**Location:** contracts/stencils/autonomy/autonomy-kind-run-notice.md:2
**Issue:** The rules say to settle under the level the quoted notice names. `stripStamp` removes that stamp, and each verdict frame says to act on the instruction only and never on an `autonomy:` level inside the quote.

### [MEDIUM] Kind rules contradict the operator and held frames

**Location:** contracts/stencils/autonomy/autonomy-verdict-operator.md:10
**Issue:** `autonomy-kind-question.md` says to answer the question and never relay it, and it is filled into frames that say to relay it or take no step. The verdict stencil is picked independently of the kind stencil in `instructionOf`.

### [MEDIUM] A dropped check that no beam's dobby starts the relay

**Location:** internal/beamcli/dobbydeps_integration_test.go#TestHubDobbyDeps_PrimeTickEnsuresRelay
**Issue:** The diff deletes the beam half of the test. The `Loosened-Check:` trailers on the commit name only that the beam's `Tick` is now non-nil, which is a design fact and not a measured cause, and no other test asserts that a beam's tick starts no relay.

### [MEDIUM] Carried `Fallback` and `MarkedAt` are untested

**Location:** internal/creelengine/fold.go:812
**Issue:** A dropped field in `carryRecords` or `applyCarried` reverts a moved or marked post after a journal rotation. No new test rotates or replays the journal.

### [LOW] Unrelated help text deleted

**Location:** internal/creelcli/cli.go:354
**Issue:** The diff removes three lines of the post command's help that no decision touches.

### [LOW] Runs re-listed for every forward entry

**Location:** internal/autonomyengine/relay.go:669
**Issue:** The lister the wiring hands in re-runs `battencli.DobbyRuns` on each call, under the module's lock.

### [LOW] One journal record per mark per tick

**Location:** internal/creelengine/fallback.go:326
**Issue:** The journal grows by a record per held question per module tick for as long as the question stays open.

### [LOW] Duplicate settle assertions in the daemon protocol test

**Location:** internal/creelengine/server_test.go#TestDaemon_Protocol
**Issue:** The row asserts the unanswered reason and the repeat refusal, which `TestStore_SettleUnanswered` already holds.

### [NIT] Stale tally in the orchroute package doc

**Location:** internal/orchroute/doc.go:20
**Issue:** The doc counts three conditions where `RunPostReceiver` lists six.

## Rejected

- Scope lens F2 (wait-reminder and catch-up seams left out of the hand-off): the wait-reminder `Post` is `slackProgramPost`, which posts to the Slack program and not to the orch, so D1's hand-off does not apply; the lens could not show the catch-up seam posts to the orch.
- Code-correctness note that `postNotice` returns an `orch()` error bare: `notifyPrime` returned it bare before the diff, so nothing changed.
- Code-tests note that the module-signed and program-has-read rows are missing from `TestRunPostReceiver`: the rule takes no sender and the module posts through the creel client, never through orchroute, and a fresh tick record is written only after a successful mailbox read, so the condition holds by construction; a missing test for one case is no finding.
- Code-tests note that the module test does not assert the relay record's removal of a settled entry: no data is lost, so it is no finding.
