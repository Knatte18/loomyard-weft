---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `recorded-llm-session-standin` has stopped at round 1 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F18` (MEDIUM): The peer run fabric-core-merge-landing, halted at Code-Bouncer, has changed internal/mergeresolve/mergeresolve.go, its test, internal/loomcli/landingdeps.go and docs/research/no-fake-other-modules.md. This task drives the real mergeresolve.Resolver.Resolve in D6 and D7 and edits that doc in D8. The record and the support log's peer read never name that run. Fix: For the parent: decide whether this task lands after `fabric-core-merge-landing` and builds on its mergeresolve and merge-surface changes, or proceeds now and leaves the rebase to whichever lands second. The writer then names the peer and the order in Open risks, or in D6 and D8 when the order is settled.
- `F19` (MEDIUM): D6 and D7 rest on three billed tier3 recordings that only the operator may run. The record leaves that approval to mid-run (Open risks: a declined or failed recording leaves D7 unmet), so the run may reach its D7 cards with no recording and no settled way forward. Fix: For the parent: confirm before Plan that the operator will run the three `tier3` recording tests when the run asks, or rule the fallback, for example that the task lands the kit, the seams and the contract tests and leaves D7's row move to a board note. The writer then records the answer in Open risks or D7.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D2 says replay runs the hidden lym hook verbs and that no bare lym from PATH runs, but those verbs are bare `lym` commands that D3's lym path seam never reaches; they are installed by default, so a replay runs whatever lym the host PATH holds. Fix: In D2, drop the claim 'so no bare `lym` from `PATH` ... runs' and say which `lym` the replayed hook commands reach: the edit-record hook (`editRecordHookCommand`, `lym shuttle <edit verb>`) and the batching-nudge hook (`batchingNudgeHookCommand`, `lym shuttle <batching verb>`) call bare `lym`, installed whenever `shuttle.edit_loop_edits` is above 0 in a non-interactive run and `claude.batching_nudge.enabled` is true (both are on in the templates). Recommended, within the record's Out scope line: D5's spawn runs `sh` with a `PATH` whose first entry is a directory holding only the `lymbin`-built `lym` the test hands the world. Add that to D5's exemption bound as what the spawn lets through: any `lym` verb those commands start, run from that binary. Alternatively, D3 adds the two commands to the `lym` path seam, which changes production hook text and must then be named in Scope. Add a `tier1` criterion that a replayed after-edit hook runs the world's `lym`, not one from the host PATH.
- `F2` (BLOCKING): The runner names each run directory with a random id from crypto/rand that has no seam. The launch pointer, the settings path and every hook command's events path carry that directory, so the recorded launch can never match and no binding in D4 can know the value beforehand. Fix: Settle in D3 and D4 how the run directory reaches a binding. Either (a) add a run-id source to D3's seams, set through the same `shuttleengines` entry point or on the runner beside `shuttleengine.Runner.SetClock`, and filled by `llmrec` with the recording's placeholder value; or (b) state in D4 that `llmrec` binds a value minted during the replay on first sight, by its shape (as `tmuxrec` already does for inject buffers and pids), naming the run id as one such value. State the bound of whichever you pick: an unset run-id source keeps `newRunID` in `internal/shuttleengine/rundir.go`. The D1/D2/D4 criterion's 'bindings that differ from the recording's in every placeholder' then covers it.
- `F3` (BLOCKING): The fixer-fixed scenario cannot serve the row it replaces. The queue's culprit gate passes only once fail.txt is deleted and committed, and D2 refuses to save a deletion or an index change. D6's turn makes no commit, so the real fixer judge reads a dirty tree and re-prompts or halts instead of landing. Fix: Make D6's `fixer-fixed` and D7 agree with the queue fixture and the real fixer. (1) In D6, have the turn edit the gate's file so the gate passes, commit that edit as one single-parent commit (D2's commit kind), and then write its report. A turn that leaves the tree dirty meets the fixer's dirty-tree re-prompt in `internal/landingshed/fixerrun.go`. (2) In D7, say that the rows built on `culprit` and `failingGate` in `internal/loomcli/finalize_queue_integration_test.go` take the scenario's gate file and broken content in place of `fail.txt` and `test ! -e fail.txt`. Name the bisect rows' gate as changing with them, and say what each of those rows still pins. Or keep `fail.txt` for the bisect rows and give only the culprit fixer row the scenario's fixture.
- `F4` (BLOCKING): Recording against the operator's logged-in config directory has no stated bound. Every live session of the account writes registry entries, transcripts and history there during a tier3 run, and the directory holds credentials. The Constraint's stripping step then edits the recording after D6's replay check, which writes content into a recording against PATTERN-test-stand-ins. Fix: In D3 or D2, state which provider files the recorder takes and the bound: only files under the session's own transcript directory and registry entry, named by the recorded session id, plus a closed list of other paths. A path outside that list fails the save, naming it; credentials files and other sessions' files never enter a recording. In the Constraints, replace 'stripping anything secret' with: a recording that holds a secret is refused at save, naming the path, and is recorded again, never edited. Also state how the operator's config-dir path in the launch line's CLAUDE_CONFIG_DIR export is bound as a placeholder, so no home path lands in `testdata`.
- `F5` (BLOCKING): D4 and D7 have the world and the moved queue rows skip on an OS other than the recording's. PATTERN-test-speed's 'No test skips by design' allows only the tier selector's skip and a skip naming a missing prerequisite; a test bound to one OS sits in a file only that OS compiles, or its row is not generated. Fix: In D4 and D7, replace the run-time OS skip with the PATTERN-test-speed forms. A recording-backed test or row is not generated on another OS (the loop passes over it before `t.Run`), or it sits in a file whose name or build constraint compiles only on the recordings' OS. Say what the moved rows cover on other OSes afterwards. If none, say so in D7 as the bound of the move.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `unattended`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add recorded-llm-session-standin`, then record the segment's outcome with exactly one of:

- `lym loom circling continue recorded-llm-session-standin` for a round over the amended record
- `lym loom circling accept recorded-llm-session-standin` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin`.

## What to do

Settle the question only when a recorded operator decision answers the envelope's question directly.
A recorded operator decision is one of:

- A passage of the task's board entry that the entry marks as an operator decision with a date, as `Operator decision (<date>)` does.
- A board note whose body states that it records an operator decision.
- A decision-record entry added with `--by operator` that is already in the committed decision record when the escalation arrives.
- A Discussion answer that the support log's `## Interview` shows the operator gave.

These never count: an `Idea` or agent-suggestion passage, an operator view not marked as a decision, a decision-record entry added with `--by arbiter` or `--by parent`, a writer's auto-pick, and an `## Auto-mode assumptions` entry.
`--by` is an unverified label, since only `--by arbiter` is restricted, so a `--by operator` entry counts only when it was in the committed decision record before the escalation.
Never settle a question whose answer widens the task's scope, and never accept over an open design-wrong finding unless a recorded operator decision covers that finding.
At cause `budget`, decide nothing: report back to your parent session what the cause names,
which the parent settles by accepting the round or ordering another one.

When a recorded operator decision answers the question:

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add recorded-llm-session-standin --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept recorded-llm-session-standin` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue recorded-llm-session-standin` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/recorded-llm-session-standin`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
