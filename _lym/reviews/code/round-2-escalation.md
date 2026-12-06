---
round: 2
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Code-Bouncer`, round 2

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Code-Bouncer` for task `python-gate-plans` has stopped at round 2 and is `awaiting` a decision.
The cause is `decision`:

- `circling`: the judge found no progress on recurring gating findings, or a design-wrong finding returned after a continue.
- `budget`: the budget is spent and the round cannot settle as an accept by itself:
  BLOCKING findings are still open, the round's live gate is red, or the soft-cap rule could not read its inputs.
  The detail below, when present, names which.
  A round whose review also holds `decision`-class findings reaches this cause when such BLOCKING findings are open,
  and its detail names those findings.
- `hard-cap`: the round is at or past the perch's hard cap with a design-wrong finding still open, or a continue was recorded there.
- `decision`: the round's review holds a finding the review cannot settle itself.
- `stalemate`: the review target stayed unchanged for the configured number of rounds in a row,
  or the fixer deferred a carried finding in this round and the round before, so another round would defer it again.
  The detail below, when present, names each such finding and the fixer's reason.

### Decision findings

Each finding below is a question the review could not settle itself.
Where an arbiter runs, it settles each finding the board entry and the decision record answer before the parent sees it.
Settle each remaining finding yourself when it is a run-level call, and put it to the operator only when it is a design question, unless a recorded operator decision answers it.

- `F2` (MEDIUM): No recording pins junitNamesTest on a test in a Test class, a parametrized case or a same-named test of another module, since the recordings under internal/gatecli/testdata/junit hold only module-level tests run from the test file's own directory, and a session cannot record one while lym sessions refuse python Fix: Two choices for the run's parent. Accept the gap: junitNamesTest's class, parametrized-id and other-module matching stay untested. Or build what is missing: the parent or the operator sets shuttle.deny_python to false for the hub, and a session records with a real pytest run a JUnit file of a failed parametrized method of a Test class under an inner rootdir. The session adds it under internal/gatecli/testdata/junit with its source line in sources.txt, and a row of TestPythonRedFirstCallRun_RunsTheChangedTestsInACheckoutOfTheBase in internal/gatecli/redfirstpython_integration_test.go names it in its recordings map, which pythonTierRuns.run copies unchanged into request.junitFile.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): internal/gatecli/doc.go is 1010 lines, past PATTERN-file-length's 1000-line cap, and the ratchet in cmd/lym/filelength_test.go does not list it; the base held 987 lines, this task's python red-first paragraph took it to 1009, and this round's unran-test sentence at line 706 to 1010 Fix: Bring internal/gatecli/doc.go from 1010 lines to 1000 or fewer, checked with wc -l, without adding a ratchet entry. The python red-first paragraph, lines 690-709 (20 lines), repeats facts the doc comments of pythonRedFirstCall.run, isTestSide and linkVirtualEnvironments in internal/gatecli/redfirstpython.go already state, and it fits in 10 lines. Replace lines 690-709 with these 10 lines, each under 120 characters of text: (1) `Under the python scoper the changed tests are the test functions `pythonimpact.ChangedTests` names.` (2) `The verb writes the base's tree into a temp checkout through fabric.` (3) `Every changed test-side file, `conftest.py` files included, keeps its working-tree text there.` (4) `The `.venv` of the worktree root and of each tier's `dir` is linked into the checkout through `fslink`.` (5) `It runs once each tier of the key that holds `{targets}` and sets `results: junit`, with the checkout as its root.` (6) keep line 699 as it is. (7) `The verdict reads each tier run's own JUnit file, kept outside the checkout, whatever the tier's exit code.` (8) `A test is red when a failed or errored test case names it, or a collection error names its file.` (9) `Bound: a package the virtual environment installs in editable mode reads the worktree's sources,` (10) `unless pytest puts the checkout's first on the import path, as its `pythonpath` setting or a flat layout does.` The three unjudged-exit lines 704-706 are dropped from the paragraph; carry their one case the exit-code list lacks into its bullet at line 718, rewritten on the same single line as `or when a C# change's tests cannot be selected or run, or a Python change's cannot be run or one ran in no tier.` That nets 1010 - 20 + 10 = 1000. Each line here is a candidate I read in the file and checked against the code it describes; the fixer may word them otherwise as long as the file ends at 1000 lines or fewer and each fact stays true.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

The task's scope closed before this segment, so `lym loom decision add` refuses every entry but a bug entry's.
Record a finding that asks only for a bug entry's `No test seam` or `No bug fixed` entry with `lym loom decision add python-gate-plans --by parent`.
Rule each finding the decision record already asks for in scope by passing its id to `--in-scope` on the continue verb below; the next round's fixer then takes it.
File every other call as a board note for a new task with `lym board upsert` and kind note.
The verbs that record the segment's outcome:

- `lym loom circling continue python-gate-plans --in-scope <finding-id>`, the flag repeated per finding, for a round whose fixer takes the findings ruled in scope
- `lym loom circling accept python-gate-plans` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans/_lym/reviews/code/round-2-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans/_lym/reviews/code/round-2-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans/_lym/reviews/code/round-2-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add python-gate-plans --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept python-gate-plans` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue python-gate-plans` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/python-gate-plans`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
