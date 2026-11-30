---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md:30
    summary: "The 'Two shapes of core rule' shared decision moves the pull, the Bolt pull, the hub pull, the replays, the reconcile sweep and the parent relation to core judges with no phase requests or action list. D2, D3 and D6 and three acceptance criteria require a snapshot read in phases, an action list, a per-verb tier0 table of phase requests and action order, and a tier1 seam test per flow shape. No Added after Discussion entry licenses the departure."
    fix: "Choose one, through the parent. (a) Accept the judge shape: the parent records an Added after Discussion entry saying that a verb whose reads interleave with decisions keeps its reads and effects in the engine and asks core judges, and that the criteria on phase requests, action order and the flow-shape seam test bind only the flows of cards 4 and 9. The overview then cites that entry by title. (b) Keep D2 and D3 as written: cards 5 to 8 and 11 recast each verb as a rule run by runRule, with phase requests for the reads (D2's further phases cover the read-only-when-asked case the shared decision cites), action kinds for the effects (tag, reset, cherry-pick replay, by-entry apply, fast-forward, junction removal), a checkFlow table per verb and one tier1 seam test per flow shape."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/06-replay-classification.md:68
    summary: "Card 6 drops internal/boardengine from replay_integration_test.go, but that file defines boardEntry, boardFileOf, withBoardTitle, withBoardStatus, withBoardCreated, boardTitles and statusJSON, which other files of the same test package call. pushclasses_integration_test.go:202 (no card) and boltpullfirst_integration_test.go:451-464 (only the later card 8) still call them, so card 6's commit does not compile the fabricengine test package."
    fix: "In card 6's Tests paragraph, replace 'and the file drops its internal/boardengine, internal/heddleengine and internal/testkit/boardkit imports' with: the board helpers boardEntry, boardFileOf, withBoardTitle, withBoardStatus, withBoardCreated and boardTitles stay in replay_integration_test.go with its internal/boardengine import, because pushclasses_integration_test.go:202 and boltpullfirst_integration_test.go:451-464 still call them; the file drops internal/heddleengine and internal/testkit/boardkit. Name pushclasses_integration_test.go's use of the board file as an instance D12 leaves to the last part's guard, filed as a board note. Card 8 states that its boltpullfirst subtest at :448 moves to TestBoltReplayByEntry (see F15), after which the helpers' only fabric caller is pushclasses."
  - id: F3
    severity: BLOCKING
    class: scope
    origin: handler
    location: _lym/plan/06-replay-classification.md:71
    summary: "Card 6 moves TestOneRepositorySecondMachine_AdoptPullAndReplay whole into internal/boardengine. Most of its subtests pin fabric alone: adoption, pull, records-push replay, takeover landing, the live local branch, checkout, PushWeft and owner archives. D12 moves only a test that pins the other module's behaviour. The moved body also calls helpers that only fabricengine's test package holds: oneRepoPairFabric, oneRepoPushRecords, oneRepoRecordsTip, oneRepoBoardSlugs, refLines, namespaceHeadsPrefix, namespaceBoardRef, namespaceTagsPrefix and statusJSON."
    fix: "In card 6, drop the Create target plan:internal/boardengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay and the Delete target internal/fabricengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay, and add the Edit target internal/fabricengine_test#TestOneRepositorySecondMachine_AdoptPullAndReplay (checked with validate-plan --overlay, no new blocking finding). Rewrite the D12 bullet as follows. Only RejectedBoardPushReplaysOntoOrigin, which pins the board replayer's by-entry merge, moves, as a row of TestBoltReplayByEntry. The other subtests stay in fabricengine, and pairOnBoth drops boardkit.InstallReplay: their records commits sit on paths no run owns, so weftEndedByOrigin reads no run ledger. TakeoverLandsTheEntryInTheNamespace drops its hand-written statusJSON at shedrun's path, either by installing its own TreeStatusRel and StatusLock with opaque bytes as newTakeoverFixture does, or by moving to internal/shedengine's takeover tests. The test file then drops shedrun and boardkit; oneRepoBoardSlugs, and the boardengine import with it, go once their one caller moves."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/03-run-record-seams.md:44
    summary: "Card 3 says the partial installs leave the replays of cards 5 and 6 never a nil function. But newTakeoverFixture installs RunRecordPaths with only TreeStatusRel, and card 3 adds only RunsRootRel, RunDirRel and SelfRunID. Card 5 makes finalizeEnteredRead call RunRecordPaths.StatusFile, and RefuseUnsupplied checks only the pointer (requiredseams.go:88-93), so a replay of an ended run under that fixture calls a nil function."
    fix: "In card 3's partial-install sentence, add StatusFile under the fixture's own root to newTakeoverFixture's install (internal/fabricengine/takeoverrun_integration_test.go:49), beside RunsRootRel, RunDirRel and SelfRunID; installRunRecordPaths already sets StatusFile."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/08-bolt-and-hub-pull-verdicts.md:60
    summary: "The criterion of a printed-mutations test per moved verb is unmet. Bolt.Pull and PullThenCommitWritten get no literal list of their own, PullHub's list holds no replay or set-aside entry, and no card asserts the KindTagCreated entries a set-aside replay records (replay.go:575) through a printed path. Card 7's literal list covers only a plain replay."
    fix: "Card 8: TestBolt_PullThenCommitWritten's 'a board commit of an unrelated entry over a moved upstream replays' row (or its moved successor) asserts the result's Mutations as a literal list written against today's code. Card 5: one TestReplayFinalizeCheck row whose commit is set aside asserts (*Fabric).Pull's printed Mutations as a literal list holding the set-aside tag's tag_created entry. Card 6: one TestBoltReplayByEntry row that sets a commit aside asserts the Mutations its pull recorded in the same way."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/08-bolt-and-hub-pull-verdicts.md:42
    summary: "BoltPullFacts holds only ReplayDirty and ReplayDiverged. Today a replay error of any other kind is returned (bolt.go:381-382), including card 5's seam refusal from withoutFinalizeEntered and ErrReplayerMissing, but the judge names no answer for it. Card 5's TestReplayRefusesAnUnsuppliedCodec Bolt.Pull row relies on that error coming back."
    fix: "In card 8's Bolt pull paragraph, state that a replay error that is neither ErrReplayDirty, ErrReplayConflict nor a destructive refusal is returned by the engine before BoltPullNext is asked, as today, and add a TestBoltAndHubPullVerdicts note that the judge takes no fact for that state."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/02-stencil-source.md:66
    summary: "Card 2 says TestStencilBaseByStamp reaches FileAtRevision's not-found branch, a revision that does not hold the path included. But its only commits are seedStencil calls that add or change the stencil (stencilhistory_integration_test.go:21-122), so the nil, false, nil answer and StencilBaseByStamp's skip go untested."
    fix: "In card 2's Tests paragraph, add a TestStencilBaseByStamp subtest that commits the stencil's deletion between two seeds and asserts the stamp of the older seed is still found, so PathRevisions lists a revision without the path and FileAtRevision answers not found."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/06-replay-classification.md:64
    summary: "Card 6 moves every remaining Bolt subtest to TestBoltReplayByEntry, driven through (*Bolt).Pull. But 'An ended entry's local Bolt and prime-weft commits are set aside and the rest replays' (replay_integration_test.go:928-975) also replays the prime weft through ReplayWeftForTest, which Bolt.Pull never reaches and boardengine cannot call. The card does not say where the weft half goes."
    fix: "In card 6's D12 bullets, split that subtest. Its board half becomes a TestBoltReplayByEntry row over Bolt.Pull, with neve ended on origin's ledger through boardkit. Its weft half is held by the kept Weft row 'A run's commits are set aside under tags when the entry is done on origin' (replay_integration_test.go:366), which asserts the same set-aside and replay of the prime weft, so it needs no successor; name that in the change description."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/06-replay-classification.md:67
    summary: "Card 6 keeps the Weft group in fabricengine because its commits are records files only fabric reads. But its rows commit statusJSON, a hand-written shed status, at _lym/shed/neve/status.json, shed's run directory spelled out (replay_integration_test.go:222, 324, 371), which D12 bars as fabricated stand-in data for another module."
    fix: "In card 6's Weft bullet, have the kept Weft rows commit opaque bytes (for example a notes file) under the run directory RunRecordPaths.RunDirRel names for neve, read from the installed seam, in place of statusJSON at a hard-coded _lym/shed path. statusJSON then has no caller left in fabricengine once card 5's Finalize rows and F3's takeover subtest have moved, and it goes."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/08-bolt-and-hub-pull-verdicts.md:70
    summary: "Card 8 says TestWorktreeSeam_Events uses heddle only to observe fabric and is to be rewritten over a recording seam of its own. But it already installs its own recording seam (worktreeseam_integration_test.go:212). Heddle appears only in 'A clone leaves the prime rendered by the heddle seam' (:328-347), which pins heddle's rendering and is lost by the rewrite. The file also imports internal/fabriccli, a package above fabric under D12, and the card leaves that import standing."
    fix: "In card 8's TestWorktreeSeam_Events paragraph, replace the rewrite with two steps. Drop boardkit.InstallReplay at :204, moving the Bolt pull row's commits onto an unclaimed path. Move the heddle subtest to internal/heddleengine's external tests at its tier1, keeping its assertion that the clone's prime CLAUDE.local.md opens with heddleengine.Marker. Name the file's remaining internal/fabriccli use in its clone subtests as left to the add-and-clone part (D9), filed as a board note."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/05-ended-and-finalize-rules.md:97
    summary: "Card 5 moves the EndedSet group whole to a tier1 TestEndedSetOnOrigin, while its own tier0 TestEndedRuns holds the rules of three of those rows: a done entry at origin's tip, one only local Bolt holds, and a reused slug with another created stamp. That is the same rule at two tiers, which the parent's added entry deletes rather than moves."
    fix: "In card 5's EndedSet bullet, keep in TestEndedSetOnOrigin only the two rows that pin an engine read: the entry pruned after the local fast-forward, for origin's ref over the local tip, and the entry done then pruned, for the history walk. Delete the three rows TestEndedRuns holds, naming the core row for each in the change description."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/04-code-tip-settle-core.md:84
    summary: "The ReturnToPreviousTransition row of TestRunRecordVerbs_RefuseAnUnsuppliedSeam asserts the records branch's local and origin tips unchanged, so nothing was fetched. A fetch moves neither of those, so the row passes even if the refusal moves after repo.Fetch (codetipsettle.go:58-66)."
    fix: "In card 4, have that row move origin's records branch from a second checkout first, then assert refs/remotes/origin/<records branch> in the pair's records worktree still names the old tip after the refused call."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/06-replay-classification.md:43
    summary: "Card 6's Intent edits stencilcommit.go's file comment, which stops naming the test for a droppable seed commit, but no target covers that comment. Adding internal/fabricengine/stencilcommit.go under Edit is refused by redundant-file-target, beside the Delete targets IsSeedCommit and underSubtree in that file."
    fix: "No target fix passes redundant-file-target. Drop the file-comment clause from card 6's Intent and leave the comment's update to the code review of card 6's diff; or, if the comment must change, say so in the Intent beside the IsSeedCommit deletion, since that deletion is what falsifies it."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/04-code-tip-settle-core.md:103
    summary: "Card 4's ImpactSummary names the only caller, battencli's give-up. But UpstreamRunUnfinished, which gains the new seam refusal, is called by fabriccli's anchor deps (anchordeps.go:177, reached from anchor.go:290)."
    fix: "Reword card 4's ImpactSummary: ReturnToPreviousTransition's one caller is battencli's give-up and UpstreamRunUnfinished's is fabriccli's anchor verb; both are untouched, and they meet the new refusal only in a process with no seams installed."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/08-bolt-and-hub-pull-verdicts.md:17
    summary: "Card 8 moves a boltpullfirst subtest into card 6's TestBoltReplayByEntry as a row, but lists that test under no target."
    fix: "Add plan:internal/boardengine_test#TestBoltReplayByEntry under card 8's Edit (checked with validate-plan --overlay together with F3's fix, no new blocking finding), and name the moved subtest, 'a board commit of an unrelated entry over a moved upstream replays and the write runs' (boltpullfirst_integration_test.go:448)."
---

### [BLOCKING] Judges in place of phased snapshots and action lists, with no recorded licence

**Location:** `_lym/plan/00-overview.md:30`

**Issue:** D2 has the core answer each phase with a refusal, an action list or a request for the next phase.
D3 makes every effect an action and every mid-flow re-read a boundary or a phase.
D6 and the acceptance criteria want, for each moved verb, tier0 rows of its phase requests and action order, and one tier1 seam test per flow shape that asserts the snapshot.
The plan runs only the code-tip settle (card 4) and the fast-forward (card 9) that way.
Cards 5 to 8 and 11 keep the engine's reads, effects and sequencing, and add pure judges the engine calls after each read.
The overview justifies this by the merge checks' shape and by D2's no-more-git-processes promise.
But the merge checks sit inside runRule flows, and D2 itself provides read-on-request phases for that promise.
The decision record carries no entry licensing judges for whole verbs, so the plan departs from the answer key.

### [BLOCKING] Card 6 strands board helpers that other fabric test files call

**Location:** `_lym/plan/06-replay-classification.md:68`

**Issue:** `replay_integration_test.go:161-232` defines the board and status helpers.
`pushclasses_integration_test.go:202` (no card) and `boltpullfirst_integration_test.go:451-464` (card 8, later) call them.
Card 6's drop of the `boardengine` import therefore breaks the package's compile at card 6.
Both the affected-set and repo-invariants lenses found this; it is merged here.

### [BLOCKING] Card 6 moves fabric's own one-repository tests into the board module

**Location:** `_lym/plan/06-replay-classification.md:71`

**Issue:** `TestOneRepositorySecondMachine_AdoptPullAndReplay` (`onerepository_lifecycle_integration_test.go:410-695`) asserts fabric's adoption, pull, records-push replay, takeover landing, live-branch probe, checkout, PushWeft and owner archives.
Only `RejectedBoardPushReplaysOntoOrigin` pins the board's replayer.
D12 moves a test to a module's package only when it pins that module.
A test that uses the module for setup is rewritten over fabric's state.
Several of these subtests are also other parts' concerns (D9).
The moved body depends on fabricengine-only test helpers (`clone_singlerepo_integration_test.go:32-37`; `onerepository_lifecycle_integration_test.go:34,111-178`), which the affected-set and repo-invariants lenses each reported; that is merged here.

### [MEDIUM] newTakeoverFixture keeps a nil StatusFile once card 5 reads it

**Location:** `_lym/plan/03-run-record-seams.md:44`

**Issue:** `takeoverrun_integration_test.go:49` installs only `TreeStatusRel`.
Card 5 routes `finalizeEnteredRead` through `RunRecordPaths.StatusFile`, but card 3 does not add it to this fixture, which contradicts card 3's own promise.
Both the repo-invariants and guard-reach lenses found this; it is merged here.

### [MEDIUM] No printed-mutations test for the Bolt pull or a set-aside replay

**Location:** `_lym/plan/08-bolt-and-hub-pull-verdicts.md:60`

**Issue:** The acceptance criterion asks one test per moved verb to pin its printed `mutations` array.
Cards 7, 8, 9 and 11 add literal lists for `Fabric.Pull`'s plain replay, `PullHub`, `FastForwardPair` and the reconcile.
`Bolt.Pull`, `PullThenCommitWritten` and a replay that records a `tag_created` entry for a set-aside commit (`replay.go:575`) get none.

### [MEDIUM] BoltPullNext has no answer for an ordinary replay error

**Location:** `_lym/plan/08-bolt-and-hub-pull-verdicts.md:42`

**Issue:** `bolt.go:371-383` returns any replay error other than dirty, conflict or destructive refusal.
The judge's facts and answers do not express that, and card 5's refusal test depends on it.

### [MEDIUM] FileAtRevision's not-found branch is claimed covered but is not reached

**Location:** `_lym/plan/02-stencil-source.md:66`

**Issue:** `TestStencilBaseByStamp` only seeds the stencil, so every listed revision holds the path.

### [MEDIUM] The combined board and weft set-aside row cannot run through Bolt.Pull

**Location:** `_lym/plan/06-replay-classification.md:64`

**Issue:** The row at `replay_integration_test.go:928` asserts both replays.
`boardengine`'s external tests reach neither `ReplayWeftForTest` nor the weft through `Bolt.Pull`.

### [MEDIUM] The kept Weft rows still feed fabric a hand-written shed status

**Location:** `_lym/plan/06-replay-classification.md:67`

**Issue:** `statusJSON` and the literal `_lym/shed/neve/` paths (`replay_integration_test.go:222,324,371`) are shed's data and shed's layout, not fabric's.

### [MEDIUM] The worktree-seam rewrite misreads the test and drops heddle's assertion

**Location:** `_lym/plan/08-bolt-and-hub-pull-verdicts.md:70`

**Issue:** The test already records events through its own seam (`worktreeseam_integration_test.go:212`).
Its one heddle subtest (`:328-347`) pins heddle's render on a clone, which D12 sends to heddle's package.
The `internal/fabriccli` import (clone subtests) stays a D12 breach that the card neither cuts nor files.

### [MEDIUM] The EndedSet group moves rules a tier0 table already holds

**Location:** `_lym/plan/05-ended-and-finalize-rules.md:97`

**Issue:** Three of the five rows (`replay_integration_test.go:462,515,533`) assert rules that `TestEndedRuns` rows hold: an ended run at the tip, an absent slug and a mismatched stamp.

### [LOW] The seam refusal row cannot show nothing was fetched

**Location:** `_lym/plan/04-code-tip-settle-core.md:84`

**Issue:** The local and origin tips stay put across a fetch, so the row does not pin the refusal's place before the fetch.

### [LOW] stencilcommit.go's file-comment edit has no target

**Location:** `_lym/plan/06-replay-classification.md:43`

**Issue:** The Intent changes a comment that no target covers, and `redundant-file-target` refuses the file target beside the card's member deletions in it.

### [LOW] Card 4's ImpactSummary misses UpstreamRunUnfinished's caller

**Location:** `_lym/plan/04-code-tip-settle-core.md:103`

**Issue:** `fabriccli/anchordeps.go:177` calls `UpstreamRunUnfinished`, which gains the new refusal.

### [LOW] Card 8 edits card 6's TestBoltReplayByEntry without listing it

**Location:** `_lym/plan/08-bolt-and-hub-pull-verdicts.md:17`

**Issue:** Card 8 moves a subtest into another card's test, but its target list omits that test.

## Rejected

- repo-invariants finding 4, TestMain beside the tier1 tests: card 2 names `TestMain` as a target and prescribes no file for it. `PATTERN-test-speed` already governs where the executor puts it, so the card breaks no rule.
- guard-reach finding 4, the nil `StatusFile` under `newTakeoverFixture`: a duplicate of repo-invariants finding 3, kept as F4.
- affected-set finding F2 and repo-invariants finding 2, the helpers the moved one-repository test cannot reach: folded into F3, whose fix keeps that test in fabricengine.

## Focus departures

- "Test rewrites that drop boardkit.InstallReplay (cards 6, 7, 8): read each affected test and its replay path…": I read the replay paths (`weftEndedByOrigin`, `pullFetched`, `replayBolt`) and confirmed that commits on unclaimed paths reach no run ledger. I did not read each of card 7's five pull tests or card 8's lock tests in full to confirm that cherry-pick replay still reaches the lock and pause behaviour each one pins, so that part of the entry is undriven.
- "Judge and flow fidelity (cards 4, 7, 8, 9, 11)": I walked cards 4, 7 and 8 against `codetipsettle.go`, `pull.go` and `bolt.go`. I did not walk cards 9 and 11 against `parenttips.go` and `reconcile.go` line by line.
