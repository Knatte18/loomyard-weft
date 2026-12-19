---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/plan/13-boardcli-cut.md:20
    summary: "Card 13 drops TestTriageStart's refusal subtests as the board's triage guard's, but every one is boardcli's own refusal in triagestart.go, so the cut leaves the agent-live and agent-ended run-state guard and the owner-machine refusal with no holder, against D6."
    fix: "Rewrite step 3 of card 13 to drop the claim that the refusals are internal/boardengine's triage guard's. They are boardcli's own: triagestart.go:124 (run agent's session), :155 (a note listed twice), :174 (worktree level), :213 (no note), :288-293 (agent-live and agent-ended) and :337 (owner machine). D5 keeps one refusal and the start, while D6 keeps a row for a case that guards run state and deletes no test whose rule sits in no row. The parent rules between two choices. (a) Keep AStartWhileTheRecordStandsIsRefused, which guards a second start over a live or ended record, as the one kept refusal, plus AMachineThatDoesNotOwnThePrimeIsRefused (PATTERN-owner-machine), and drop the other four with the reason that they pin boardcli wording no lower package tests. (b) Keep all six refusals as rows of the kept TestTriageStart over its one hub, at no new hub cost. Unverified: whether internal/dobbyengine/triageagent_test.go, which names the refusal constants, asserts any of these refusals through TriageStart."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/05-boardengine-writer-flow.md:24
    summary: "Card 5's row list drops checks of the deleted TestSetOwners and TestRegisterMachine that no named row or table holds: the refusal rows' kept commit, unchanged local board and backoff delays, the first write's commit contents and subject, and a registration clash met after the pull with origin unmoved."
    fix: "Add rows to TestConcurrentWriterFlow in card 5's row list. (1) UnreachableOriginAtPull refuses with ErrOwnerOriginUnreachable and leaves the local head and board.json unchanged. (2) TransportFailureAtPush keeps the owner commit locally with origin at the seed and BackoffSleep called with 1s, 2s and 4s. (3) DirtyPull refuses naming `lym board sync` with the local board unchanged. Source: ownerset_integration_test.go:279-359. (4) The first owner write commits board.json, README.md, the board data file and the board page with the subject `board: owner neve for beamer` (ownerset_integration_test.go:238-276). (5) A second clone's RegisterMachine whose pulled registry holds the name is refused with a *RegistrationError naming osl46 and leaves origin's head unmoved, and a repeat registration pushes nothing (registrysetter_integration_test.go:34-53). TestBoardWrite_PullAndPushOutcomes (ownerplan_test.go:420-520) holds only the error classification of boltSkipError, ownerPushError and afterOwnerPush, and TestRegistryCheck holds Check over a given registry, not over the pulled one. Unverified: that each moved assertion still fails once the code it covers is broken."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/15-creelengine-delivery-action.md:16
    summary: "D3 moves the delivery action per strand inside the worker methods, but card 15 moves only probe's four-way dispatch. The ring, bell, answer-window and grace decision inside worker.wakeHookStrand, which most TestScheduler_HookWake cases drive, stays inline, yet the card claims its table holds the decision those cases reach."
    fix: "Extend card 15 with a second pure rule for worker.wakeHookStrand (deliver.go:298-335). It decides over the hook wake state (ids, mark, waiting), the idleness reading, now and the last waiter end, and returns whether to read idleness next, whether to mark the ring answered, and ring, bell or nothing. Facts name the read due next, so Idle is read only when the rule asks (D2). Add `worker.wakeHookStrand` under Edit and the table rows for ring, re-ring of the same set, bell after grace, no bell within ringAnswerWindow, and an answered ring. Alternatively, drop the sentence saying TestDeliveryAction holds what TestScheduler_HookWake reaches, and state in card 18 that TestScheduler_HookWake's ring and bell cases stay."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/18-creelengine-cut.md:20
    summary: "The redundancy report runs and judges top-level tests only (cmd/testtiming/main.go:72-76), yet cards 18, 20 and 25 delete the subtests and table cases the report lists, and cards 9, 13, 18, 20 and 25 take its second run as proof that no deleted test held a rule alone. The report lists no subtest and cannot see a rule whose only holder is gone."
    fix: "In step 2 of cards 18, 20 and 25, split the deletion. The report names the removable top-level tests. Each subtest and table case the card cuts, such as TestStore_Mail's cases, TestCreelCLI's subtests and the loop tests' subtests, is cut only against a table row or kept flow the card names, and each goes into the rule map with that holder. In step 5 or 6 of cards 9, 13, 18, 20 and 25, replace 'confirm no kept test lost its only holder' with what the after run shows: the removable list over the kept tests, each listed one read against its holder, with the rule map as the check that every deleted test's rule has a holder (D6's bound)."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/07-boardengine-reconcile-flow.md:14
    summary: "Cards 7, 8 and 12 append to `.scratch/test-cut-figures.md`, which card 1 creates, with no After edge to card 1. Cards 2, 3, 8, 10, 11, 14-17, 19 and 21-24 edit tests with no edge to card 1. Nothing then keeps card 1's before figures ahead of the first test edit, as D8 requires."
    fix: "Add `1-boardengine-hold-judgement` under **After:** in cards 2, 3, 7, 8, 10, 11, 12, 14, 15, 16, 17, 19, 21, 22, 23 and 24. Create the field above **Intent:** where a card has none; card 12 already lists `11-boardcli-intake-rules`. Checked with `lym loom validate-plan --overlay` over all sixteen cards together: no new finding beyond the baseline."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/19-creelcli-shared-hub.md:29
    summary: "On the shared hub, rig.asStrand lists each step's strand in the one fake delivery. creelfake.Delivery.SetStrands replaces the whole list (creelfake.go:96-105), and the daemon's paneOfPeer keys panes by pid, the last listed winning (identity.go:159-172). Steps that make the test process a pane therefore wipe or collide with each other's strands, a case D5's sharing conditions do not name."
    fix: "In card 19, state that on the shared hub rig.asStrand replaces the fake delivery's strand list with the calling step's strand alone, and that a shared-hub step relies on no strand an earlier step listed. Add to the sharing check that a step placed on the shared hub lists only its own strands with the test process's pid. Read each shared-hub step at cli_test.go:689, :1595, :1826 and :2176 against it, and move a step that relies on another strand's listing to a hub of its own."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/14-creelengine-tenting-rules.md:29
    summary: "Card 14 words judgeSenderTented's no-pane branch as tented only when the pane listing was unreadable. Today senderTented also counts a sender tented when any live strand's pane pid is unknown (identity.go:165-167, tenting.go:91-93), so a narrower fact lets a tented sender's mail through as untented."
    fix: "In card 14's judgeSenderTented bullet, say that senderTentFacts carries paneOfPeer's `unreadable` result, set both for a strand listing that failed and for a live strand with no pane pid. Add a TestTentingRules row: a live strand with no pane pid and no pane found reads tented."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/25-slackengine-cut.md:22
    summary: "Card 25 deletes TestInboundRead's BodyOverCreelsCapIsAnsweredNotPosted whole as a re-check of creel's value. Its OverTheCap row also asserts the inbound read's own reaction to a refused post: one answer in the channel, nothing posted, and the cursor moved past the message (inbound_test.go:1776-1801). D6 licenses deleting only the check of creel's value."
    fix: "In card 25 step 3, delete only the AtTheCap row, which pins creel's 4096-byte value. Keep the OverTheCap case as a row of TestInboundRead's flow asserting no post, one answer and the cursor past the message, or name the kept subtest that asserts the same reaction to a creel refusal of a post. Unverified: whether another TestInboundRead subtest already asserts that reaction."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/12-boardcli-intake-flow.md:46
    summary: "Card 12 repoints the PATTERN-tent-exits line to TestIntakeFlow's rows 'in the file that holds it' without naming the file or the rows. It also skips the commit-message rule-map step that the overview's figures-and-map decision applies to it."
    fix: "In card 12, name the file TestIntakeFlow is created in, such as internal/boardcli/intake_test.go, and the two row names the line cites, such as the tented close and the unclosed import. Write the repointed line as '`TestIntakeFlow`'s rows <name> and <name> in `<file>`'. To the Record sentence at :50, add 'and write those rule-map lines into this card's commit message body', as cards 4-9 do."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/07-boardengine-reconcile-flow.md:23
    summary: "The keep and move lists for shared boardengine test helpers miss some helpers, and card 7 gives a false reason for one move. entryJSON, titledEntryJSON, writeRunStatus and teardownRecorder in originreconcile_integration_test.go serve card 6's flow and endedset_integration_test.go. Card 5 names neither installReplayers, unreachableOrigin, failOnSleep and originOwners nor the statuspushed tests they serve. Card 4 leaves writeBoardFile and bareRemoteHead unnamed. addPublishedPair does not call publishBoard."
    fix: "In card 7, correct the call chain to say that the registrations call publishReconcilePairs, which calls addPublishedPair. Move publishBoard only if a kept flow calls it. Name entryJSON, titledEntryJSON, writeRunStatus and teardownRecorder as moving into hubtemplates_integration_test.go beside the other helpers while card 6's flow uses them. In card 5, name installReplayers, unreachableOrigin, failOnSleep and originOwners as staying for statuspushed_integration_test.go's tests until card 6 deletes them. In card 4, name writeBoardFile as staying for buildOwnerFixture, and bareRemoteHead and the engine's syncFixture as deleted with TestSync_Scenario."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/12-boardcli-intake-flow.md:6
    summary: "TestIntakeFlow's strand rows are built today on newStrandBoard, verdicts, issueNumbers and newTestShuttle in intakestrand_test.go. Card 12's Uses and keep list leave them out, while its rule that helpers only the deleted tests used go with them covers them."
    fix: "Add `internal/boardcli#newStrandBoard`, `internal/boardcli#verdicts`, `internal/boardcli#issueNumbers` and `internal/boardcli#newTestShuttle` to card 12's **Uses:**, and name them in the keep sentence beside fakeInbox."
  - id: F12
    severity: LOW
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/26-builder-caps.md#TestCreelCLITests_StayWithinTheBuilderCallCap
    summary: "Cards 1, 2, 4-8, 10, 11, 14-16, 21-23 and 26 create tests at a stated tier without naming their file. cmd/lym/tiertags_test.go fails a file whose tests name two tiers, and tierpurity_test.go bans spawning calls in a tier0 file. Several of these packages mix tier0 and tier1 files, creelcli's cli_test.go among them."
    fix: "In each card that creates a test, name a file that holds tests of that tier only. For instance, card 26 puts its three cap tests in internal/boardengine/buildercap_test.go, internal/boardcli/buildercap_test.go and internal/creelcli/buildercap_test.go. Alternatively, add to the overview's rules-stay-in-their-package decision that each new tier0 table goes in a new file holding only tier0 tests."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/04-boardengine-sync-flow.md:43
    summary: "Card 4 repoints boardtest/doc.go's line to bench_cli_test.go but keeps its claim that the git and integration suites sit behind the integration build tag, which tiertags_test.go forbids and bench_cli_test.go does not carry."
    fix: "Change card 4's doc.go sentence so that the rewritten line says bench_cli_test.go's benchmarks run at tier1 through tiergate.Require, with no build tag. Also drop the doc's claim that each `*_test.go` unit-tests the source file beside it (boardtest/doc.go:3)."
  - id: F14
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/03-boardengine-table-folds.md:10
    summary: "Card 3 leaves for the coder whether an existing replayRow already holds the by-entry merge. TestFabricReplay's DifferentEntriesChangedOnTheTwoSidesBothLand (replay_test.go:496) is that row, so the card plans a row that likely already exists."
    fix: "In card 3, read DifferentEntriesChangedOnTheTwoSidesBothLand at replay_test.go:496 against BoardPullsOfDifferentEntriesBothMachinesChanged's first step (boltreplay_integration_test.go:368-390), and record the outcome in the card. If the row holds the merge, the card adds no row and names it in the rule map. Otherwise, state the literal base, origin and commit entries of the new row."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/17-creelengine-rig.md:28
    summary: "Card 17 says newFlaggedEnv and newHubPair become options or methods over env, and that the daemon rig builds its store through the same path. But newHubPair builds two daemon rigs, not envs (crosshub_test.go:49-63), and the daemon rig holds no store, since creelengine.Run opens it."
    fix: "In card 17, fold only newFlaggedEnv into newEnv, as an option that sets the flag directory, seeds it and runs ReconcileFlags. Name newHubPair, with its hubPair type, as moving unchanged beside rig as a builder over two rigs. Drop the clause about the daemon rig building its store through the same path."
  - id: F16
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/14-creelengine-tenting-rules.md:22
    summary: "judgeTentedSend takes the way forward as a string. refuseTentedReceiver would then call the way-forward function, which can call the Tenting seam's RelaunchWayForward, on every tented send before the judgement, where today it calls it only on a refusal (tenting.go:158-171)."
    fix: "Change judgeTentedSend's signature to `func judgeTentedSend(facts tentedSendFacts) (readReceiver, refuse bool)`. refuseTentedReceiver words the error with wayForward(receiver) only when refuse is true, and the table asserts the refuse verdict, with the refusal's words asserted through one row of TestStore_TentedSenderMail. Unverified: whether RelaunchWayForward reads anything."
  - id: F17
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/23-slackengine-relay-rules.md:24
    summary: "forwardedToEnsure returns the slug failures apart from the orchs to ensure. ensureForwardedChannels then joins slug failures ahead of ensure failures, where today it joins them in forwarding order (relay.go:405-420), which changes the warning relayStart logs."
    fix: "Change forwardedToEnsure to return one ordered list of steps, each an orch to ensure or a slug error. ensureForwardedChannels walks it, ensuring or recording each in forwarding order, so the joined error keeps today's order."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/16-creelengine-mail-rules.md:46
    summary: "TestMailRules' row 'a strand holding an orch' cannot reach the orch-hold refusal for a task strand. privileged() is false for a non-orch strand, so the first check, 'may not hold another strand', refuses it first (seam.go:185-186)."
    fix: "Change the row to an orch strand or an EXTERNAL sender holding an orch, asserting the orch refusal's text, and keep the task-session row for the first refusal."
  - id: F19
    severity: NIT
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/05-boardengine-writer-flow.md:45
    summary: "Card 5 adds SetHoldSetterBeforePush to internal/boardengine/export_test.go, whose file header lists what it exposes (export_test.go:1-3), and no card updates the header."
    fix: "In card 5, add a sentence that export_test.go's header gains the hold setters' before-push hook among what it exposes."
  - id: F20
    severity: NIT
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/05-boardengine-writer-flow.md:45
    summary: "Card 5's deletions leave holdwrite_integration_test.go with only requireHoldRefusal, which nothing then uses, and registrysetter_integration_test.go with only its imports. Cards 6 and 7 remove a file their deletions empty; card 5 does not say so."
    fix: "Append to card 5's Helpers sentence: 'and a test file the deletions empty is removed', naming holdwrite_integration_test.go and registrysetter_integration_test.go."
---

### [BLOCKING] TestTriageStart's dropped refusals are boardcli's own, not the board's triage guard's

**Location:** `_lym/plan/13-boardcli-cut.md:20`

**Issue:** Step 3 keeps `AStartWritesTheRecordAndNamesTheNotesLeftOut` and one refusal, and drops the rest because their refusals are said to be the board's triage guard's, which `internal/boardengine` tests.
Every refusal `TestTriageStart` asserts is worded in `internal/boardcli/triagestart.go` (`:124`, `:155`, `:174`, `:213`, `:288-293`, `:337`), and the board's triage guard judges a triage strand's writes, not a start.
The agent-live and agent-ended refusals stop a second triage agent over a standing record, which is run state D6 keeps a row for.
The owner-machine refusal is the PATTERN-owner-machine bound.
D5's "one refusal and the start" and D6 then conflict, so the parent rules.

### [MEDIUM] The writer flow's rows leave TestSetOwners' refusal wiring and TestRegisterMachine's pulled clash with no holder

**Location:** `_lym/plan/05-boardengine-writer-flow.md:24`

**Issue:** `TestSetOwners`' refusal rows (`ownerset_integration_test.go:279-359`) assert that a failed push keeps the owner commit locally with origin at the seed and backoff delays of 1s, 2s and 4s, and that a refused pull leaves the local board unchanged.
`ABeamOwnerIsCommittedWithTheRenderAndPushed` asserts the commit's files and subject.
`TestRegisterMachine` asserts a clash met through the pull and no push on a repeat.
Card 5's rows list none of these, and the tables it and card 3 name hold only the error classification and `Check` over a given registry.
The card's general clause keeps a lost-data case, but the row list is what the coder builds from.

### [MEDIUM] Card 15 moves the delivery dispatch but leaves the hook-wake decision inline

**Location:** `_lym/plan/15-creelengine-delivery-action.md:16`

**Issue:** D3 moves "the delivery action per strand inside the `worker` methods".
`worker.probe` only dispatches; the decision most `TestScheduler_HookWake` cases drive is in `worker.wakeHookStrand` (`deliver.go:298-335`): ring versus bell, re-ring of the same set, `ringAnswerWindow` and `bellGrace`.
Card 15 claims `TestDeliveryAction` holds the decision those cases reach, so card 18 would cut cases whose rule no table holds.

### [MEDIUM] The redundancy report cannot list subtests or prove a deleted test's rule held

**Location:** `_lym/plan/18-creelengine-cut.md:20`

**Issue:** `cmd/testtiming`'s redundancy mode "runs every top-level test alone" and judges those runs (`main.go:72-76`).
Cards 18, 20 and 25 delete the subtests and table cases "the report lists", which it never lists.
Cards 9, 13, 18, 20 and 25 also read the second run as proof that no kept test lost its only holder.
A coverage run over the tree after the cut judges only the tests left, so a rule whose only holder was deleted does not show in it.

### [MEDIUM] No After edge keeps card 1's before figures and figures file ahead of the other cards

**Location:** `_lym/plan/07-boardengine-reconcile-flow.md:14`

**Issue:** Card 1 creates `.scratch/test-cut-figures.md` and takes D8's before figures on the tree before its own edit.
Cards 7, 8 and 12 append rule-map lines to that file and list no After edge to card 1: a dependency no ref shows, which the plan spec says is declared under `**After:**`.
Many other cards edit tests with no edge to card 1, so a batcher may run them ahead of card 1's figures.

### [MEDIUM] The shared hub's strand listing is replaced or collides across steps

**Location:** `_lym/plan/19-creelcli-shared-hub.md:29`

**Issue:** `rig.asStrand` "lists it in the fake delivery".
`creelfake.Delivery.SetStrands` sets the list anew (`creelfake.go:96-105`).
The daemon resolves a caller's pane by pid, keeping the last strand listed per pid (`identity.go:159-172`).
On one shared hub and daemon, a step that lists its strand either removes the strands earlier steps listed or, if it adds them, makes the test process resolve to whichever strand was listed last.
D5's sharing conditions do not name pane identity, and card 19 claims they hold for each placed step.

### [MEDIUM] judgeSenderTented's no-pane fact is narrower than today's rule

**Location:** `_lym/plan/14-creelengine-tenting-rules.md:29`

**Issue:** `paneOfPeer` returns a non-empty `unreadable` both for a strand listing that failed and for a live strand whose pane pid is unknown, and `senderTented` counts either as tented.
The card's wording names only the first, so a fact built from the card reads a sender untented when a live strand has no pane pid.

### [MEDIUM] Card 25 deletes the inbound read's refusal reaction with the creel cap check

**Location:** `_lym/plan/25-slackengine-cut.md:22`

**Issue:** `BodyOverCreelsCapIsAnsweredNotPosted` pins creel's 4096-byte value in its `AtTheCap` row.
Its `OverTheCap` row asserts what the inbound read does with a refused post: no post, one answer and the cursor past the message.
That reaction is the slack engine's own, and no card names a row that keeps it.

### [LOW] Card 12's PATTERN repoint names no file or rows, and it skips the commit-message step

**Location:** `_lym/plan/12-boardcli-intake-flow.md:46`

**Issue:** D9 repoints the background's line to the row or flow that now holds the rule.
Card 12 says "in the file that holds it", leaving the file and the row names for the coder to choose, so the line cannot be checked against the card.
The figures-and-map decision applies to card 12, but its Record sentence omits the commit-message body that cards 4-9 write.

### [LOW] Shared boardengine helpers are missing from the keep and move lists, and card 7 gives a false call chain

**Location:** `_lym/plan/07-boardengine-reconcile-flow.md:23`

**Issue:** `originreconcile_integration_test.go` holds `entryJSON`, `titledEntryJSON` and `writeRunStatus`, which `pushreplay_integration_test.go` and `endedset_integration_test.go` use.
Card 7 moves only three helpers and claims that `addPublishedPair` calls `publishBoard`, which it does not.
Cards 4 and 5 likewise leave cross-file helpers unnamed.

### [LOW] Card 12 leaves out the strand helpers its kept rows need

**Location:** `_lym/plan/12-boardcli-intake-flow.md:6`

**Issue:** The strand rows run today through `newStrandBoard`, `verdicts`, `issueNumbers` and `newTestShuttle`.
Card 12's delete rule would remove them as helpers only the deleted tests used.

### [LOW] New tests are placed by tier without a named file

**Location:** `_lym/plan/26-builder-caps.md#TestCreelCLITests_StayWithinTheBuilderCallCap`

**Issue:** The tier scans of `cmd/lym` fail a test file that mixes tiers, and they ban a spawning call in a tier0 file.
Many cards say only "an internal test file", in packages whose internal files are tier1, `creelcli`'s among them.

### [LOW] boardtest/doc.go keeps a build-tag claim after card 4's rewrite

**Location:** `_lym/plan/04-boardengine-sync-flow.md:43`

**Issue:** The rewritten line still says the suites sit behind the `integration` tag.
The repository forbids tier build tags, and `bench_cli_test.go` carries none.
The doc's per-source-file claim at line 3 is false once the cross-file flows land.

### [LOW] Card 3 leaves the row it adds to be found out while it runs

**Location:** `_lym/plan/03-boardengine-table-folds.md:10`

**Issue:** The card plans a by-entry merge row unless an existing row already holds it.
`DifferentEntriesChangedOnTheTwoSidesBothLand` (`replay_test.go:496`) is such a row, so the design fact can be settled at plan time.

### [LOW] Card 17's builder claims do not match the code

**Location:** `_lym/plan/17-creelengine-rig.md:28`

**Issue:** `newHubPair` returns two daemon `rig`s with the hubs seam set, not an `env`.
The daemon rig opens no store of its own: `creelengine.Run` opens one from the options.

### [LOW] judgeTentedSend's string way forward changes when it is computed

**Location:** `_lym/plan/14-creelengine-tenting-rules.md:22`

**Issue:** Today `refuseTentedReceiver` calls `wayForward(receiver)` only to word a refusal.
A string parameter has to be computed before every judgement, including the call that only asks for the receiver read, which D2 rules out.

### [LOW] forwardedToEnsure's split reorders the joined errors

**Location:** `_lym/plan/23-slackengine-relay-rules.md:24`

**Issue:** `ensureForwardedChannels` appends a slug error or an ensure error per orch, in forwarding order.
Separate `ensure` and `failures` results put every slug error first, so the warning `relayStart` logs changes.

### [LOW] TestMailRules' strand-holds-an-orch row hits the first refusal

**Location:** `_lym/plan/16-creelengine-mail-rules.md:46`

**Issue:** A task strand is not privileged, so `Store.Hold` refuses it with "may not hold another strand" before the orch check.
The row as worded cannot assert the orch refusal.

### [NIT] export_test.go's header is not updated for the new hook

**Location:** `_lym/plan/05-boardengine-writer-flow.md:45`

**Issue:** The file header lists what `export_test.go` exposes, and card 5 adds a member it does not name.

### [NIT] Card 5 does not remove the files its deletions empty

**Location:** `_lym/plan/05-boardengine-writer-flow.md:45`

**Issue:** `holdwrite_integration_test.go` keeps only an unused helper and `registrysetter_integration_test.go` only imports, which fail the build; cards 6 and 7 say an emptied file is removed, card 5 does not.

## Rejected

- None of the fork findings was rejected; affected-set F1 and repo-invariants F4 describe the same helper-list gap and are merged into F10.

## Focus departures

- "Cards 4-7, 12: each whole test or test file deleted up front. Read every deleted test whole, subtests, table rows and helpers included": read whole for `TestHoldWrites`, `TestSetOwners`, `TestRegisterMachine`, `TestEndedSetOnOrigin`, `TestBoltReplay_UnderAReplacedBoardReplayer` and `TestBoltReplayByEntry`; `statuspushed_integration_test.go`, `sync_integration_test.go`, `boardtest/sync_test.go`, `pushreplay_integration_test.go`, `originreconcile_integration_test.go` and the intake tests were read as subtest maps and helper users, not whole, within this round's reading budget.
- "Card 13 and card 25: the named cuts of TestCLI, TestTriageStart and the slackengine creel-value re-checks. Read those tests whole": `TestTriageStart` and the `BodyOverCreelsCapIsAnsweredNotPosted` subtest were read whole; `TestCLI` was read as its step list and the run-settings steps' refusal tables, not whole.
- "Card 19 against D5: read TestCreelCLI whole": the rig builders, the subtests at `:476-700`, `:1966-2200` and every placement's line were read; the remaining subtest bodies were not read whole, so each step's sharing conditions were checked only for the pane-identity case F6 raises.
