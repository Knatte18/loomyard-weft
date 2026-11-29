---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/plan/05-takeover-write-rule.md:35
    summary: Cards 5, 6 and 8 keep the step order of TakeOverRun, HandOverTips and DiscardTaskBranch in the engine with plain-fact core rules, so no tier0 core table covers those verbs' phase requests or action order and their tier1 tests assert no snapshot, against D3 and the acceptance criteria on core tables and seam tests; no Added after Discussion entry licenses it
    fix: "Choose one. (a) Carry D3: cards 5, 6 and 8 run TakeOverRun, HandOverTips and DiscardTaskBranch as core rules through runRule, as card 10 does for the merge verbs. Each rule answers phases and action lists (locks, fetches, owner archives, the entry commit and push with its wait and retry, the mark write last; the owed-tip push, archives and parent reset; the discard's tags then deletes). Each card adds a tier0 flow table pinning refusals, verdicts, phase requests and action order. Each card turns its kept tier1 test (TestTakeOverRun, TestHandOverTips, TestDiscardTaskBranch) into the flow's seam test asserting the snapshot its phases read. (b) Ask the parent, with `lym creel post --parent --expect-reply`, to record an Added after Discussion entry that accepts plain-fact rules with an engine-held step order for these flows, and that narrows the criteria on per-verb action order and per-flow seam tests for them. Then name that entry in cards 5, 6 and 8's Intent."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:repo-invariants
    location: _lym/plan/04-takeover-shed-cut.md:25
    summary: pattern/PATTERN-run-fsm.md line 65 says the takeover hand-over rule is held by TestRejectedRecordsPush_ReadsTheTakeover in internal/fabricengine; card 4 moves that test to internal/shedengine and no card edits the background, which D7 requires
    fix: "In card 4 add the target `pattern/PATTERN-run-fsm.md` under **Edit:** after `internal/fabricengine/doc.go`. Add one Intent sentence: PATTERN-run-fsm's held-by line names TestRejectedRecordsPush_ReadsTheTakeover in internal/shedengine, beside TestHandOverTips in internal/fabricengine and TestPushRun_HandsOverOnATakeover in internal/pairteardown. The plan gate passes this target change together with the other target fixes of this review (validate-plan --overlay)."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/11-merge-lifecycle-rule.md:48
    summary: internal/fabricengine/doc.go line 521 names recordedMergeGoneReason, which card 11 deletes, but card 11 holds doc.go under **Extends:**, which adds text and may not rewrite that sentence
    fix: "In card 11 move `internal/fabricengine/doc.go` from **Extends:** to **Edit:**. Add to its Intent that the sentence naming `recordedMergeGoneReason` names the core's `fabriccore.JudgeRecordedMergeGone` instead, beside the merge-surface paragraph it already adds. The plan gate passes this change together with the other target fixes (validate-plan --overlay)."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/04-takeover-shed-cut.md:146
    summary: "Card 4 says no shed data is left in takeoverrun_integration_test.go and that the rows stay as they are. Yet the kept row ARebaseThatConflictsIsAbortedLeavesTheBranchAsItWasAndNamesTheRun commits statusJSON(\"Local\") and statusJSON(\"Old\") at the status path (lines 218, 226), and statusJSON is a shed-shaped status record (replay_integration_test.go:222), the stand-in D12 bars."
    fix: "In card 4's TestTakeOverRun bullet, add a sentence. The conflict row commits two different fabric-chosen opaque records at the fixture's own status path, such as {\"kept\":\"local\"} for the local commit and {\"kept\":\"old\"} for origin's later commit, in place of statusJSON(\"Local\") and statusJSON(\"Old\"), so the replay still conflicts on that path. TestTakeOverRun is already on card 4's **Edit:** list."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/04-takeover-shed-cut.md:148
    summary: "Card 4 deletes AParentRecordsCommitOriginLacksIsArchivedAndKeptAcrossTheRetry as held by the archive row and the replay row. Neither covers it. The archive row tags only the moved pair's tips under its own slug. The replay row retries on the pair's branch with no local commit of another run. The deleted row alone asserts the parent's records commit archived under the root tag and kept across a retry on the parent's branch (takeoverrun_integration_test.go:241-268)."
    fix: "In card 4 keep AParentRecordsCommitOriginLacksIsArchivedAndKeptAcrossTheRetry in TestTakeOverRun. Replace the sentence that deletes it with the rule it alone guards: the parent's records commit origin lacks is archived under the root owner tag and replayed onto origin's new tip when the parent branch's push is retried."
  - id: F6
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/10-merge-in-rule.md:105
    summary: MergeInRule keeps an unmappable-conflict arm (reset, record delete, ErrUnmergeableState) for MergeIn, though unifyConflictPaths sets unmappable only in its loop over records-side paths and mergeIn passes none (mergepaths.go:91-98, merge.go's unifyConflictPaths call with nil), as the card itself says
    fix: "In card 10 drop the unmappable arm of MergeIn's conflict answer and the sentence that keeps it (line 105). Change the conflict bullet to say MergeIn reads the code side's conflicted paths, unifies them and ends with the unified list. The TestMergeFlows conflict row for MergeIn asserts only that answer. Merge's conflict answer is unchanged."
  - id: F7
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/03-takeover-stop-rule.md:34
    summary: "JudgeTakeover's first arm (a zero machine set or an empty slug is TakeoverNone) and its two TestJudgeTakeover rows pin a branch no caller reaches: retryWeftPush reads a takeover only when here is not zero, and calls takeoverStop only with a non-empty run slug (pushclassified.go:976-987), and primePushTakeovers passes only non-empty slugs (takeover.go:163-170)"
    fix: "In card 3 drop the first arm from JudgeTakeover's answer order, and drop the zero-machine-set and empty-slug rows from TestJudgeTakeover and the sentence at line 53 that says they pin takeoverStop's guard. Keep ZeroMachineNamesLeavesTheTakeoverUnreadAndReplays as the one test of retryWeftPush's zero-names guard, as the card already states."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-takeover-shed-cut.md:103
    summary: Card 4 says a push that reads no takeover keeps today's refusal set, but its up-front codec refusal fires for every push with non-zero machine names, including one never rejected and a pair records push through coalescePushSides with an empty slug, which never read a takeover (coalesce.go:157-160, pushclassified.go:976-987)
    fix: "In card 4 replace the sentence at line 103 with this one. A push with zero machine names keeps today's refusal set, and one with machine names refuses a missing codec up front, whether or not origin would reject it. The bound stays the next sentence's: only a process that leaves a seam unset meets it."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/10-merge-in-rule.md:73
    summary: The comment above the kept TestMergeIn_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt names recheckMergePreconditionsUnderLock and selfAbortMergeAttempt (mergelock_integration_test.go:308-311). Card 10 deletes both and lists the test only under **Uses:**, so the comment goes stale.
    fix: "In card 10 move `internal/fabricengine_test#TestMergeIn_PairTurningDirtyWhileWaitingForLock_RefusesPreservingDirt` from **Uses:** to **Edit:**. Add to its Intent that the test's comment names the core rule's under-lock recheck of the dirt and the failed start's reset action in place of the two deleted functions. The plan gate passes this change together with the other target fixes (validate-plan --overlay)."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/11-merge-lifecycle-rule.md:136
    summary: The comment at mergecrucible_integration_test.go:360, above the kept TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded, names concludeMergeSides, which card 11 deletes, and it is not among the comments card 11 rewrites
    fix: "In card 11 add `internal/fabricengine_test#TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded` to **Edit:**. Name it in line 136's list of comments that name the conclude actions of the core's rule instead. In card 9 drop that same glyph from **Uses:**, since the gate's uses-later-target check refuses a Uses of a target a later card edits. With both changes the plan gate passes together with the other target fixes (validate-plan --overlay)."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/02-takeover-entry-seam.md:17
    summary: internal/shedengine/doc.go's status codec section says StatusLastMachine and StatusRecorded supply the codec fabric's seam takes (doc.go:104-108); card 2 adds the takeover decoder, filled through ParseStatusTolerant, and no card edits that section
    fix: "In card 2 add the target `internal/shedengine/doc.go` under **Edit:**. Add to its Intent that the status codec section also names ParseStatusTolerant's Takeover field as the source of the codec's takeover decoder. The plan gate passes this change together with the other target fixes (validate-plan --overlay)."
  - id: F12
    severity: LOW
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/02-takeover-entry-seam.md:44
    summary: Card 2 puts the tier0 TestTakeoverEntry_DeclaresShedsTakeoverKeys into the shedengine_test package card 1 creates, without naming its file, while card 1's file holds tier1 tests and PATTERN-test-speed asks that one test file name one tier
    fix: "In card 2's test bullet, name the file: `internal/shedengine/takeoverentry_test.go`, package shedengine_test, holding only tier0 tests. In card 1's Intent, name its tier1 file, `internal/shedengine/takeoverrun_integration_test.go`, which card 4's moved tests join."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/11-merge-lifecycle-rule.md:142
    summary: "Card 11 deletes TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides as held by the attempt-incomplete row and TestMergeState_ResetMergeSides. The deleted test also shows that MergeAbort recovers a record whose records outcome is empty (mergecrucible_integration_test.go:122-140). No planned TestMergeLifecycleFlows row walks MergeAbort over such a record."
    fix: "In card 11's TestMergeLifecycleFlows bullets add a row: MergeAbort over a record whose records outcome is empty and whose code side is staged at its start lists the ActionMergeReset to the code start and the ActionMergeRecordDelete. Name that row beside the attempt-incomplete row as what holds the deleted test."
  - id: F14
    severity: LOW
    class: decision
    origin: handler
    location: _lym/plan/04-takeover-shed-cut.md:114
    summary: "Card 4 states that a batten record on origin that does not parse now fails in HandOver and HandOverOwnedElsewhere with the caller's own wrap, in place of fabric's message naming the path in the tree. That changes printed text, which D5 says stays, while card 4 and D13 claim D5 holds for each caller. The new signatures return no path the caller could print."
    fix: "Choose one. (a) Accept the changed text and ask the parent, through `lym creel post --parent --expect-reply`, to record the departure from D5 as an Added after Discussion entry. Card 4 then names that entry. (b) Keep the text. OriginBattenStatus and OriginParentRunStatus return the record's tree path beside the bytes and found, and card 4's callers wrap a parse error as `parse <path> at <tip> in <root>` as today. That widens D13's stated signature, so (b) also needs the parent's word."
---

### [BLOCKING] The takeover write, hand-over and discard keep their step order out of the core

**Location:** `_lym/plan/05-takeover-write-rule.md:35`, with `_lym/plan/06-handover-rule.md` and `_lym/plan/08-task-patch-discard-rules.md`

**Issue:** The overview's shared decision "which flows run through `runRule`" keeps the engine's step order for the takeover write, the hand-over, the weft integration and the discard's tip choice. It asks plain-fact core rules at each decision.
Card 5 says outright that `TakeOverRun`'s "order of locks, fetches, archives, writes and fast-forwards stays in the engine".
D3 makes the core return an action list in which "every mid-flow re-read … becomes such a boundary or a snapshot phase", and leaves the engine "a loop whose only rules are the error-to-class mapping and the archive tag push's inner retry". It also names ordering promises as core rules.
The criteria ask "for each moved verb, its refusals, its verdicts, its phase requests and its action order" in a tier0 core table, and a seam test per flow shape that asserts the snapshot its phases read.
`TakeOverRun`, `HandOverTips` and `DiscardTaskBranch` are moved verbs, and their kept tier1 tests assert no snapshot.
Their ordering promises therefore stay untested at tier0: pair branch before parent, every archive before the entry, the hand-over mark written last.
The overview cites part 3's smaller rules as precedent, but no entry of the decision record licenses the departure.
Focus directive 6 asked whether the answer key licenses it: it does not.

### [MEDIUM] PATTERN-run-fsm still places the moved takeover test in fabric

**Location:** `_lym/plan/04-takeover-shed-cut.md:25`

**Issue:** `pattern/PATTERN-run-fsm.md:65` says the rule is "Held by `TestRejectedRecordsPush_ReadsTheTakeover` and `TestHandOverTips` in `internal/fabricengine`".
Card 4 re-creates `TestRejectedRecordsPush_ReadsTheTakeover` in `internal/shedengine_test` and deletes it from fabric.
D7 says every PATTERN background naming a moved symbol moves in the same change, and no card lists the file.
Two lenses reported this; it is kept once.

### [MEDIUM] Card 11 cannot rewrite the doc sentence naming a function it deletes

**Location:** `_lym/plan/11-merge-lifecycle-rule.md:48`

**Issue:** `internal/fabricengine/doc.go:521` names `recordedMergeGoneReason`, and card 11 deletes it.
The card lists `doc.go` under **Extends:**, which adds text without changing what is there, so the stale name has no card to fix it.

### [MEDIUM] TestTakeOverRun's conflict row keeps shed-shaped status bytes

**Location:** `_lym/plan/04-takeover-shed-cut.md:146`

**Issue:** Card 4 replaces the fixture's `statusJSON` bytes with an opaque record "so no shed data and no `shedrun` call is left in the file", and says "The rows stay as they are".
The conflict row commits `statusJSON("Local")` and `statusJSON("Old")` at `f.statusRel` (`takeoverrun_integration_test.go:218,226`).
`statusJSON` marshals `current_producer`, `state` and `history` (`replay_integration_test.go:222`).
That is a hand-written shed record, which D12 bars.

### [MEDIUM] A deleted TestTakeOverRun row's named successors do not hold it

**Location:** `_lym/plan/04-takeover-shed-cut.md:148`

**Issue:** The archive row (`ALocalTipOriginLacksIsArchivedAndPushedBeforeTheReset`) tags only the moved pair's code and records tips under the run's slug.
The replay row (`ATakeoverPushRejectedOverTheOldOwnersLaterTransition…`) retries on the pair's branch, with no local commit of another run to keep.
Only `AParentRecordsCommitOriginLacksIsArchivedAndKeptAcrossTheRetry` asserts two things: the parent's `root` owner tag, and this machine's other commit surviving a retried push of the parent's branch.
The change description would then name successors that do not hold the assertion.

### [LOW] MergeInRule carries an unmappable arm no input reaches

**Location:** `_lym/plan/10-merge-in-rule.md:105`

**Issue:** `unifyConflictPaths` sets `unmappable` only while walking records-side paths (`mergepaths.go:91-98`), and `mergeIn` passes `nil` for them.
The card concedes this and still keeps the arm and a row for it.
The rubric counts that as a guard with no input that reaches it.

### [LOW] JudgeTakeover's zero-names and empty-slug arm is unreachable

**Location:** `_lym/plan/03-takeover-stop-rule.md:34`

**Issue:** Both callers decide the zero machine set and the empty slug before any takeover read (`pushclassified.go:976-987`, `takeover.go:163-170`).
So the core arm and its two rows pin a branch nothing reaches, while the kept engine row already pins the real guard.

### [LOW] The push refusal is wider than card 4 states

**Location:** `_lym/plan/04-takeover-shed-cut.md:103`

**Issue:** The up-front codec refusal keys on non-zero machine names alone.
A push that is never rejected, or a pair records push with an empty slug, reads no takeover, yet it refuses in a process with no codec.
So the sentence "A push that reads no takeover keeps today's refusal set" is false.
Production installs every seam, so behaviour there is unchanged.

### [LOW] A lock-wait test comment names two functions card 10 deletes

**Location:** `_lym/plan/10-merge-in-rule.md:73`

**Issue:** `mergelock_integration_test.go:308-311` names `recheckMergePreconditionsUnderLock` and `selfAbortMergeAttempt`, and card 10 lists that test only under **Uses:**.

### [LOW] A crucible test comment names concludeMergeSides after card 11 deletes it

**Location:** `_lym/plan/11-merge-lifecycle-rule.md:136`

**Issue:** `mergecrucible_integration_test.go:360` sits above the kept `TestMergeCrucible_AbortRefusesAnAttemptWhoseConcludeLanded`.
Card 11's list of comments to rename misses it.
The plan gate refuses card 11 targeting it while card 9 lists it under **Uses:**, so the fix also drops card 9's Uses line.

### [LOW] Shed's doc still lists two codec members

**Location:** `_lym/plan/02-takeover-entry-seam.md:17`

**Issue:** `internal/shedengine/doc.go:104-108` says `StatusLastMachine` and `StatusRecorded` supply fabric's status codec.
Card 2 adds a takeover decoder built on `ParseStatusTolerant`, so the paragraph goes incomplete.

### [LOW] The tier0 parity test has no file of its own

**Location:** `_lym/plan/02-takeover-entry-seam.md:44`

**Issue:** The only file card 1 creates in `shedengine_test` holds tier1 tests.
Card 2 names no file for its tier0 test, so it may land beside them, against PATTERN-test-speed's one tier per file.

### [LOW] The abort recovery of an incomplete record loses its only test

**Location:** `_lym/plan/11-merge-lifecycle-rule.md:142`

**Issue:** `TestMergeCrucible_ContinueRefusesAttemptThatNeverReachedBothSides` also asserts that `MergeAbort` clears a record whose records outcome is empty and restores both heads.
The named successors cover the refused continue and a reset over git.
No row covers the abort rule's answer for that record.

### [LOW] A record that does not parse prints different text after the cut

**Location:** `_lym/plan/04-takeover-shed-cut.md:114`

**Issue:** Today `originStatusAtTip` wraps a parse error with the record's tree path, tip and repository.
After card 4 the caller decodes bytes with no path, and the card itself notes that the message changes.
D5 says every verb prints the same, and no added entry records this departure.

## Rejected

- guard-reach finding 2: MergeAbort's records-side conclude-landed check, which no record today's verbs write can reach. Today's `concludeLandedReason` checks both sides. A record left on disk by an earlier lym reaches it. Keeping it is D5, not a new guard.
- repo-invariants finding 1 at BLOCKING: kept as F2 at MEDIUM. The stale background text breaks no PATTERN rule's behaviour; it is a missed D7 file.

## Verdicts on the focus entries

- Cards 2 and 4, seam refusals: `ReadUpstreamTakeover`, `TakeOverRun` and the push entries refuse before they act, and each refusal has a planned row in `TestInstallRequiredSeams`. The claim about pushes that read no takeover is F8.
- Card 4, the cut's reach: every caller and use found is inside card 4's targets. Found, absent and parse-error outcomes keep their shape, but the parse-error text changes (F14).
- Cards 3 and 4, test moves: all fourteen rows of `TestRejectedRecordsPush_ReadsTheTakeover` are accounted for, and the moved tests can be built from exported surfaces, `internal/hubforge`, `internal/testkit/boardkit` (`BoardFile`, `InstallReplay`) and `internal/gitkit`. The opaque record of `TestTakeOverRun`, at a fabric-chosen path through the seam setters, fits D12 and D13's sequential rule, except for the conflict row (F4) and one false successor claim (F5).
- Card 1, byte pin: the entry's machine, subject and time come from the request, and the status fields come from the test's own `writeShedStatus`. `state.WriteJSON`'s output is deterministic, so a literal holds. The test calls only `TakeOverRequest` and `TakeOverRun`, whose signatures cards 2 to 4 keep. Not a defect.
- Shed bytes and adapters: the code-tip settle half of the criterion belongs to the code-tip concern of a later part. `codetipsettle.go` still imports shed, and this part's Goal delivers only the takeover write's pin. Not a defect.
- Cards 5 to 8 against D2 and D3: not licensed (F1). `DiscardTaskBranch` asserts its exact mutation entries. `TakeOverResult` and `HandOverResult` carry no mutation record (`verbresults.go:576`).
- Core import boundary: the layout types the cards name (`PushNotice`, `MachineNames`, `MergeOptions`, `MergeResult`, `MidMergeState`, `WeftWarpSlug`) are in `internal/fabriclayout`, and `fabricvocab`'s owner set already holds `internal/fabriccore`. Not a defect.
- Compile and cross-card consistency: no deleted symbol has a code use outside its card's targets. The stale comments and docs are F3, F9 and F10.

## Focus departures

- "Cards 3, 6, 8 and 9, stepped checks: compare each core rule's order, asks and answers with today's function …". I compared `takeoverStop`, `primeTakeovers`, `MergeInOnly`, `archiveDiscardedTips`, `pickMergeSourceSHA`, both sync reads and the three conclude checks with their cards and found them in today's order. I did not trace `pushOwedCodeTip`'s and `parentAheadByOwnMergeOnly`'s bodies past the part `handover.go` shows up to line 260, so card 6's owed-tip order is unverified beyond the guard-reach lens's tracing.
- "Card 10, flow fidelity … without an added git process?" and "Card 11, flow fidelity …". I walked `mergeIn`, `Merge`, `syncSideBeforeMerge`, `selfAbortMergeAttempt`, `recheckMergePreconditionsUnderLock`, `MergeContinue`, `MergeAbort`, both staging verbs, `MidMerge`, `MergeStateActive` and `runRule`, and found every branch expressible. One case needs the reader to know its verb: `MergeContinue` wraps a failed post-conclude head read as "resolve checkout HEAD after merge", while `mergeIn` and `Merge` return it raw. I did not read `MergeBlocked` or `readForeignProbes`.
