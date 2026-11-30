---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `closed-area-on-landlock-abi9` has stopped at round 1 and is `awaiting` a decision.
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

- `F14` (MEDIUM): The board entry's Idea asks to rewrite the P7 records, while this run stores the Sketch on T2 and changes no P7 entry, leaving P7's stored ABI 8 record and its parts `area-creel-identity`, `area-seccomp-core`, `area-host-exits` and `area-apparmor-barrier` stale. Only the parent can say what the task is for. Fix: For the parent, choose one. (a) Accept the Sketch on T2 as meeting the entry, with the parent folding it into P7 after approval with `lym board upsert --record-file`, re-filing the parts and removing `area-apparmor-barrier`, P7 still parked; the writer then drops the Open risks question. (b) Have the run itself write P7's records, which the parent records as an added decision naming the entries the run may change.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): Turning the area on over a live hub leaves its host tmux server, the agents in its panes, dobby, creel daemon and relay running outside the area, and D7 then refuses the host verbs that would stop them. Fix: In D3, have `lym area start` refuse, before it spawns the supervisor, while the hub has a process outside the area's scopes: a tmux server answering on the host socket `/tmp/tmux-<uid>/<hub key>`, a process in the hub's `runproc` records (dobby, a run, the relay), or a creel daemon holding the hub's `daemon.lock`. The refusal names the way forward `lym area stop`. Widen D3's `lym area stop` so it also ends those host-side processes through `runproc`'s end verbs and kills the host tmux server, D7 already exempting `lym area`. State in D3 that the hub's own creel socket directory is created empty by `lym area start`, so no host daemon's socket is left in it. Add a `tier2` criterion: with a hub running outside an area and its area file written, `lym area start` refuses naming `lym area stop`; after `lym area stop` no host server, dobby or creel daemon of the hub lives and `lym area start` boots.
- `F2` (BLOCKING): The `window` verb checks the worktree path and then hands it to Konsole and the host `lym reed attach`, so an agent that swaps `<hub>/wt` for a symlink into a fake hub under the area root gets a host attach that finds no area file and runs that fake hub's reed `tmux` script on the host. Fix: In D13's `window` bullet and D7's attach rule, have the supervisor pass the hub to the attach explicitly (its root and hub key as arguments), and have the host `lym reed attach` take the hub from that argument, never from the cwd. Before it reads anything, the attach opens the worktree with `openat2` and `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH` from a descriptor on that hub root, `fchdir`s into it, and refuses when the descriptor's directory is not a direct child of the root. Extend D3's symlink rule to every working directory a host process takes under an area hub. Add a `tier1` criterion: a `window` request for `<hub>/wt` that is replaced by a symlink into the area root after the check opens no attach outside the area and never runs the linked reed config's `tmux`.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the task's `beam.autonomy` is `full`, or cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add closed-area-on-landlock-abi9`, then record the segment's outcome with exactly one of:

- `lym loom circling continue closed-area-on-landlock-abi9` for a round over the amended record
- `lym loom circling accept closed-area-on-landlock-abi9` to proceed

Then resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add closed-area-on-landlock-abi9 --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept closed-area-on-landlock-abi9` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue closed-area-on-landlock-abi9` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/closed-area-on-landlock-abi9`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
