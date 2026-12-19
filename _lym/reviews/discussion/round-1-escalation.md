---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `test-cut-landing-fabric` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`.
Run `lym loom call-rules` before you decide anything: it says what each cause means and how the run's parent settles it.

### Decision findings

Each finding below is a question the review could not settle itself,
or a design finding the round's fixer handed to you, with its reason, because no fix round can build it.

- `F3` (MEDIUM): fixture-pair-add-followup-603b7a (T2, at Code-Burler-Fix) rewrites internal/gitrepo/pushdestination.go and the push tests, while D3 moves the push-destination rules and D6 folds the push tests. No Added after Discussion entry or Decision for test-cut-landing-fabric note answers it, so it is the parent's question and D3's push move cannot be planned as final until it is answered. Fix: For the run's parent: choose (a) this task waits for fixture-pair-add-followup-603b7a to land, with depends_on set by the parent, so D3's push-destination move and D6's push flow are planned over its landed code; or (b) D3 drops the push-destination and record-push moves and D6's push flow leaves internal/gitrepo/pushdestination.go's tests alone, recorded as an Added after Discussion entry.
- `F9` (LOW): testtiming-redundancy-memory (T6, running at Darn-Write) is not landed, and a redundancy run over landingshed or gitrepo may grow as the loomcli run did. Whether D9's runs wait for it is the parent's call: this run cannot set depends_on, and no Added after Discussion entry or Decision note answers it. Fix: For the run's parent: choose (a) D9's report card waits for testtiming-redundancy-memory to land, with depends_on set by the parent; or (b) D9's runs go ahead serially as written, accepting the memory risk of one large run.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D6's landingshed flows have no stated way to get a real Deps. The batch needs Deps.MemberDeps, which only loomcli's unexported memberLandingDeps fills in production. The member entry is written by landingqueue.Store.Join, not by a landingshed writer. The existing flow builder, newFinalizeAt over NewTestDeps, carries MergeShuttle plus the always-alive parentlock.Store and git closures that D4 removes. The auto-mode assumption leaves the batch's reachability for Plan to confirm. Fix: In D6's landingshed bullet and rationale, and in place of the Auto-mode assumption: (1) Name landingqueue.Store.Join (internal/landingqueue/queue.go) as the writer of the member's entry. Say its PID and StartTime are the test process's, and say the flow leaves landingqueue.Store.Alive nil, so landingqueue.Store.Live falls through to parentlock.ProcessAlive. (2) Decide how the flows fill Deps.MemberDeps, the member's TaskHead (batchMember.atEntryHead in internal/landingshed/finalize_batch.go), and for the narrowed gate ChangedPaths and GateNarrowingTrusted, with no new stand-in. Either a production builder that landingshed or loomcli exports does it (loomcli's memberLandingDeps in internal/loomcli/landingdeps.go is unexported today, so the record names the export), or the batch and narrowed-gate cases become landingcore rows and those two flows are dropped from D6 and its criterion. (3) Name the Deps builder the new flows start from in place of newFinalizeAt over landingshed.NewTestDeps (internal/landingshed/finalize_integration_test.go, internal/landingshed/export_test.go), since that builder sets Deps.Shuttle to a shedfake.MergeShuttle and carries stand-ins D4 removes. (4) State what the flow asserts of the member after the batch lands, given that no member Finalize runs. Then delete the Auto-mode assumptions bullet. Unverified: that an exported member-deps builder can run in landingshed's external test package without importing anything that itself needs a live strand.
- `F2` (BLOCKING): D4 rests on a false premise. It keeps fakePRSessions, which no test declares any more: the PR session tests already run the real shuttleengine.Runner over tmuxrec at tier0. Its rationale says no admitted LLM or GitHub stand-in exists, but ghrec exists and loomcli uses it. D11 would then keep a gone fake's inventory row as open work. Fix: In D4, drop fakePRSessions from the kept standing fakes. Restate the rationale with the facts: internal/testkit/ghrec stands in for GitHub but holds only the pull-request-edit recording. landingshed's PR session tests already run shuttleengine.Runner over tmuxrec (prSessionWorld in internal/landingshed/prreview_session_test.go). So fakePullRequestAPI and closeRecordingAPI stay because no recording covers their scenarios, and a recording is made only against real GitHub. Then decide for fakeFixerSeats whether it stays for that reason or moves onto the tmuxrec session stand-in, and state the bound. In D11, add that the fakePRSessions row of docs/research/no-fake-other-modules/loom-landing.md is marked done, replaced by prSessionWorld over tmuxrec. In support-log.md's Rejected alternatives, correct the GitHub-or-LLM bullet the same way. Unverified: whether seatengine runs over tmuxrec at a tier the fixer tests could take.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add test-cut-landing-fabric`.
The verbs that record the segment's outcome:

- `lym loom circling continue test-cut-landing-fabric` for a round over the amended record
- `lym loom circling accept test-cut-landing-fabric` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when a recorded operator decision needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric`.

## What to do

Settle the round as the run's parent's section of `lym loom call-rules` says, running every command in `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric`:

1. Record the call, or rule on it once the task's scope is closed.
2. Record the segment's outcome with exactly one of:
   - `lym loom circling accept test-cut-landing-fabric` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue test-cut-landing-fabric` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric`.

Then report back to your parent session what you settled and recorded,
or the question you could not settle, with the run still `awaiting`.
