---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A paused listed run holds its stalls and drops their posts instead of carrying the memory unchanged, which would have kept reminding of a held stall. A stall not yet chased counts its interval anew from the lift instead of staying unchased for good. The single Stall became a Stalls list so question stalls fit."
  - id: F2
    disposition: fixed-differently
    reason: "The button is read once, when the post is made; a line owed then is sent until it lands. Re-reading it on each retry would settle a line the relay had already dropped from Slack once the button was pressed."
  - id: F3
    disposition: fixed-differently
    reason: "ErrNoOrchStrand counts as chased only under full, where a post follows; under true the chase is retried, since counting it would lose the only chase. The stall post now reads 'nothing settled it since its chase fell due at', which is true when no orch was there."
  - id: F4
    disposition: fixed-differently
    reason: "The creel probe lists every open question of the hub's strands in one call, and the wiring picks the run's agents' ones, instead of a per-strand list that would need a strand listing first. An orch strand's own question is left out."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The latch clears only when no listed run has autonomy on or an unread level, so the level is now read for every listed run. Clearing on an empty driven set warned again after a pause with neither cause cleared."
  - id: F10
    disposition: fixed-differently
    reason: "The dobby's own test asserts that its posted lines open with slackengine.SevereHaltPrefix. This joins writer and parser with no new export and no test in beamcli; the header's slug and key stay pinned by the literal lines on each side."
  - id: F11
    disposition: fixed-differently
    reason: "No hubforge hub: dobbySlackReach resolves the machine's per-user Slack paths, so its logic moved to slackReachOf over told paths, tested over temp files. decisionRecordedAfter is tested over a temp hub directory."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

## Changes

- F1: the severe memory outlives a pause, a cancel under way, a failed level read, a child read as absent and an unread stop record (`ChildReading.HaltUnread`).
  The dobby's second cleanup of unlisted runs was removed: the state record already drops their entries.
- F2, F3: `StallState.OrchSentAt` and `dobbyengine.ErrNoOrchStrand`; orch send failures log once per episode.
- F4: creel verb `open-questions` (`Store.OpenQuestions`, `GoClient.OpenQuestions`), the `Severe.Questions` seam and a `question-<id>` stall.
  Role text, config template comment, research note and change description updated.
- F5: `contracts/orchrole/orch-role.md` Notices lists the chase line, the stall line and the Slack reach warning.
- F6, F12, F13: the missing rows. `mentionWindow` was extracted in `internal/slackcli` so the window's config key has a test.
- F7: `**Door:** one-way`, `**Blast radius:** hub`; `lym loom validate-description` passes.
- F8: a driver stall is matched on the child status's write time too.
- Comment repair after the gate's findings: the comment lines this round added that wrapped inside a sentence were rewritten as one sentence per line,
  in `internal/beamcli/dobbydeps.go`, `internal/creelengine/doc.go`, `internal/dobbyengine/severe.go` and `internal/slackcli/wiring.go`.
  Only comments changed.

Gate: after the comment repair, `lym gate test` over the changed packages, `internal/orchengine` and `contracts/orchrole` passed (3620 passed, 0 failed, 89 skipped).
Only the default tier ran.

No existing assertion was widened or removed, so no `Loosened-Check` trailer was needed.

### Red checks

Each row or test below was run with the code it covers broken, and failed.

- `TestSevereHalts_OperatorVerdictIsPosted`: the pause, level-read, absent-child, cancel, failed-post and left-listing rows.
  `OnePostUnderFull` failed on a changed prefix.
- `TestSevereHalts_StallChase`: the hold and lift rows, the revived-driver row, both no-orch-strand rows,
  the failed chase, failed stall post and failed orch line rows, the unreadable reach row and both question rows.
- `TestSevereHalts_RemindersStopAtTheEndEvent`: the paused-run and return-to-away rows.
- `TestSevereHalts_SlackReachWarning`: the autonomy-off, paused-run, failed-level-read and failed-warning rows.
- `TestReadNoticeChild_HaltFacts`: the entry-facts, no-record, index-past-history (panic) and unreadable-record rows.
- `TestDecisionRecordedAfter`, `TestSlackReachOf`, `TestAgentQuestions`, `TestStore_OpenQuestions`,
  `TestDaemon_AwaitsReplyAnswersThroughTheProtocol`, `TestMentionWindow_ReadsRemindAfterMin`: assertion failures.
- `TestOutboundRead_SevereHaltPostMentionsTheOperator`: the multi-line, no-operator, unreadable-window and failed-post rows.

## Self-check

- fix-consistency 1, MEDIUM (role text conflicts on a question's severe post): fixed.
- fix-consistency 2, LOW (hold ends the chase): fixed.
- fix-consistency 3, LOW (change description omits `orch-role.md`): fixed.
- fix-consistency 4, LOW (`severeFailures` comment): fixed.
- fix-proposal 1, MEDIUM (no orch strand loses the chase under true): fixed.
- fix-proposal 2, MEDIUM (any pause silences a chased stall): fixed, by the option it offered: the role text says so, and the behaviour stays.
- fix-proposal 3, LOW (reach latch cleared over a paused run): fixed.
- fix-proposal 4, LOW (owed orch line dropped once the button is on): fixed.
- fix-proposal 5, LOW (question stalls the orch cannot answer): fixed differently.
  The role text now covers the question's severe post; narrowing the chase to orch-held questions was not done, since a question between two agents that nobody answers is still a stall.
- fix-proposal 6, LOW (unread stop record suppresses silently): fixed differently.
  It now logs once per episode; the early return stays, since going on would judge the halt from no facts.
- fix-affected-set 1, MEDIUM (memory claim wider than the code): fixed, by narrowing the claim.
- fix-affected-set 2, LOW (role text): fixed.
- fix-affected-set 3, LOW (missing failed-stall-post and cancel rows): fixed.
- fix-code-correctness 1, MEDIUM (reach latch cleared over a paused run): fixed.
- fix-code-correctness 2, LOW (question row passes without the unread skip): fixed.
- fix-code-correctness 3, LOW (memory claim wider than the code): fixed.

## Disputed

## Deferred

No finding is deferred.

A known gap outside the paths F1 named, found by the self-check and stated in the change description:
three conditions can still end a run's severe memory and so repeat a post or chase.

- A run whose records do not read is left out of the listing, and its whole state entry is dropped.
- An unreadable respawn memory reads the child as not capped, which ends a driver stall.
- An unreadable driver lock reads the driver as alive, which ends a driver stall.

## Rulings
