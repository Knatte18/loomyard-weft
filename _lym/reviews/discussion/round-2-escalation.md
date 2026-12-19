---
round: 2
cause: decision
unreadable: false
live_red: false
at_hard_cap: true
---
# Escalation — review segment `Discussion-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `test-cut-loom-plan` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F11` (BLOCKING): The parent's added entry runs the redundancy report with -tags integration,tmux, which selects tier0 alone, and calls the after-cut report the proof that no deleted test held a rule alone, which PATTERN-test-speed and D5 deny; its cards-only-for-flows-and-rows line also leaves D3, D8 and the builderCallCap work without a card Fix: For the run's parent, which alone records or replaces an added entry (`lym loom decision add` or `lym loom decision replace`); the writer cannot edit it. Three questions need its answer. (1) The command: `tierSelection` ignores a tag that names no tier and falls back to tier0 (`cmd/testtiming/main.go:217-233`). So `-tags integration,tmux` sets `LYM_TEST_TIER=0`, and `redundancyTags` uses a given `-tags` in place of the default `tier0,tier1,tier2` (`cmd/testtiming/redundancy.go:19,61-69`). Every tier1 test skips, so loomcli's single-case flows and planglyph's eight tier1 tests are never listed, and the kept tier1 flows count as covering nothing. The choices: `-tags tier0,tier1`, or drop `-tags` to take the default with tier2. (2) The claim: the entry says the after-cut report `is the proof that no deleted test was the only holder of a rule`. `pattern/PATTERN-test-speed.md`'s Test economy section says a candidate in the report `is evidence, not a verdict: coverage blocks do not see assertions`, and keeps a candidate whose assertions differ from its covering tests. D5's line `docs/benchmarks/test-redundancy.md is evidence, never a verdict` says the same. The choices: restate the report as evidence the coder checks by hand against the kept row or flow, or keep the proof claim and rule on the conflict with the PATTERN background. (3) Cards: the entry gives cards only to new broad flows, core rows and one deletion card per package. The record also asks for D3's rigs, D8's text and allowlist updates, D4's `builderCallCap` lowering, and the Notes' `the rig card precedes its flow and fold cards`. The choices: say those get cards, or say which card carries each. Once the parent answers, the writer reconciles D5's evidence line and the support log's Rejected alternative `Deleting by docs/benchmarks/test-redundancy.md's removable lists` with the answer.

### BLOCKING findings of the round's review

- `F10` (BLOCKING): D4's loomcli tier1 bullet folds each single-case flow into the family whose hub shape it shares or where D2 moved its rule, but resumerefusal, brokerrun and smoke_prebootstrap use hubs no family uses and D2 moves nothing, so three flows, the stencilpins step's destination and resumerefusal's origin-record heal case have no home Fix: In D4's `internal/loomcli`, `tier1` bullet, replace the clause `each single-case tier1 flow folds into the family whose hub shape it shares, or goes where D2 moved its rule, stencilpins excepted as below` with one named home per single-case flow, written the way the `lintfamily` sentence is. Evidence: `resumerefusal_integration_test.go:41` and `brokerrun_integration_test.go:63` call `newWiredPairFixture`, which copies `providerlessHubRegistration` (`internal/loomcli/smoke_helpers_test.go:154-160`); `smoke_prebootstrap_integration_test.go:68` calls `newBadReedUpFixture` over `badReedUpRegistration` (`smoke_helpers_test.go:365-394`); no `*family*_test.go` file uses either template, since the families use `pairHubRegistration`, `beamHubRegistration` and `backendPairHubRegistration`. `prreview_mail` and `notifystamp` use `pairHubRegistration`, so their fold into a pair-hub family stands. Name these homes: (1) `TestLoomVerbsOverABadReedPair` stays as its own flow over `badReedUpRegistration`, shares no family hub, and is the flow the stencilpins step joins, so the phrase `the flow that holds the smoke_prebootstrap steps after the fold` becomes `TestLoomVerbsOverABadReedPair`. (2) `resumerefusal` and `brokerrun` either fold into one flow over `providerlessHubRegistration` or each stay as their own flow; the record picks one. (3) Add a sentence for `resumerefusal`'s second case, the bootstrap committing an origin record a crash left untracked (`resumerefusal_integration_test.go:66-99`). That case guards run state: its doc at line 35-36 says an untracked record would permanently fail `fabricengine.Clean`'s first precondition row. Today it enters through the unexported `c.wire` and `c.seedAndCommitBootstrap`, so D4 must give it an entry that meets D4's exported-surface criterion. Offer `lym loom step` in `TestLoomVerbsOverABadReedPair`: the test removes the tracked origin record, commits, writes it uncommitted with `fabricengine.WriteOrigin`, then enters through `lym loom step`. Today's subtest makes the same moves. `loomPreStepUnmarked` runs `seedAndCommitBootstrap` before `reed.Up` (`internal/loomcli/arm.go:720,731`), so the heal happens before the refusal at reed Up, and the step asserts the origin path clean. Unverified: that this flow's state at that point lets the bootstrap reach its origin commit, and that `runBrokerRun` (`brokerrun_integration_test.go:36`) enters through a surface `PATTERN-loom-core` lists; I did not read either.
- `F11` (BLOCKING): The parent's added entry runs the redundancy report with -tags integration,tmux, which selects tier0 alone, and calls the after-cut report the proof that no deleted test held a rule alone, which PATTERN-test-speed and D5 deny; its cards-only-for-flows-and-rows line also leaves D3, D8 and the builderCallCap work without a card Fix: For the run's parent, which alone records or replaces an added entry (`lym loom decision add` or `lym loom decision replace`); the writer cannot edit it. Three questions need its answer. (1) The command: `tierSelection` ignores a tag that names no tier and falls back to tier0 (`cmd/testtiming/main.go:217-233`). So `-tags integration,tmux` sets `LYM_TEST_TIER=0`, and `redundancyTags` uses a given `-tags` in place of the default `tier0,tier1,tier2` (`cmd/testtiming/redundancy.go:19,61-69`). Every tier1 test skips, so loomcli's single-case flows and planglyph's eight tier1 tests are never listed, and the kept tier1 flows count as covering nothing. The choices: `-tags tier0,tier1`, or drop `-tags` to take the default with tier2. (2) The claim: the entry says the after-cut report `is the proof that no deleted test was the only holder of a rule`. `pattern/PATTERN-test-speed.md`'s Test economy section says a candidate in the report `is evidence, not a verdict: coverage blocks do not see assertions`, and keeps a candidate whose assertions differ from its covering tests. D5's line `docs/benchmarks/test-redundancy.md is evidence, never a verdict` says the same. The choices: restate the report as evidence the coder checks by hand against the kept row or flow, or keep the proof claim and rule on the conflict with the PATTERN background. (3) Cards: the entry gives cards only to new broad flows, core rows and one deletion card per package. The record also asks for D3's rigs, D8's text and allowlist updates, D4's `builderCallCap` lowering, and the Notes' `the rig card precedes its flow and fold cards`. The choices: say those get cards, or say which card carries each. Once the parent answers, the writer reconciles D5's evidence line and the support log's Rejected alternative `Deleting by docs/benchmarks/test-redundancy.md's removable lists` with the answer.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add test-cut-loom-plan`.
The verbs that record the segment's outcome:

- `lym loom circling accept test-cut-loom-plan` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/_lym/reviews/discussion/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/_lym/reviews/discussion/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/_lym/reviews/discussion/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with the one option this round has.
This round is at or past the perch's hard cap, so the segment can only be accepted:
   - `lym loom circling accept test-cut-loom-plan` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/test-cut-loom-plan`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
