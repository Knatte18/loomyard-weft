---
round: 1
cause: decision
unreadable: false
live_red: false
---
# Escalation — review segment `Discussion-Bouncer`, round 1

You are a one-shot fork of the parent session of a tapestry run.
The run's review segment `Discussion-Bouncer` for task `farm-own-boundary` has stopped at round 1 and is `awaiting` a decision.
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

- `F14` (MEDIUM): the parent's decision names creel's machine mail as a consumer of the network module, while the record keeps it on its Slack relay and asks the parent whether it moves onto peer links in this task Fix: For the parent: decide whether creel's machine mail moves onto peer links in this task. If it moves, the record gains a decision for the mail channel. If it stays, the Open risk becomes a board note on the `peer-machines` project, and the record drops the line.
- `F15` (MEDIUM): the entry asks for root steps at most once per machine, while D9 needs a further root step when a hub adds an OS package after its approval Fix: For the parent: accept D9's bound that a package added after approval waits for the next approval and root step, or require a design in which a later package needs no root step. In that case the record must say how packages install without root.

### BLOCKING findings of the round's review

- `F1` (BLOCKING): D5's module tests break PATTERN-test-isolation and PATTERN-test-speed as written, since D4's counterpart list, which D7's scans apply, omits every test concern and no PATTERN change covers them Fix: In D4, extend the counterpart list with the test concerns D5 introduces: the module's tier check as the counterpart of `tiergate.Require`, its test main as that of `tmuxkit.Main`, its one test-support package as that of `internal/testkit/<kit>/`, and its re-executed helper role as the one starter of a farm server in place of `lymbin.StartFarm`. In D7, say that the tier lint, the tmux-isolation scan and the testkit scans run over `lymnet/` with those counterparts. Under `## PATTERN changes`, add a `changes` bullet for `PATTERN-test-isolation` and one for `PATTERN-test-speed` that name the `lymnet` counterparts, each within the PATTERN rule-text cap, or state in D4 that PATTERN-network-module's counterpart clause overrides those two entries' named owners inside `lymnet/`. Add a tier0 criterion that the scans pass on a module test package that uses the counterparts and fail on one that uses neither.
- `F2` (BLOCKING): neither `lym peer start` nor discovery sets the SSH destination an offer carries and the peer setup script needs, so a discovered WSL farm offers none and the one start step misses its purpose Fix: In D11, state where the serving machine's SSH destination comes from on the first run. For a WSL farm that is the Windows host's tailnet address and the proxied SSH port, which the distribution cannot read itself, so name how it learns them: from the operator once, from the Windows script's logon task, or from the dialling peer's view of the address it reached. In D12, state that a discovered offer carries that destination. Add it to the D10/D11 tier1 criterion: after `lym peer start` the offer names the destination and the peer setup script is written.
- `F3` (BLOCKING): D8 leaves `AuthorizedKeysCommandUser` unnamed while its command runs a `lym` the farm user writes, and its bound understates what a farm user that writes that binary can print Fix: In D8, name the farm user as `AuthorizedKeysCommandUser`, so sshd never runs the farm user's binary as root, and say so in the Constraints line on never-root. Rewrite D8's Bound to state what the farm user's `lym` can print: any key line, options included, for the farm account alone. Either accept that as the bound, since the farm user already holds its own shell and network, or have the root-owned wrapper keep only the key from each printed line and add `restrict`, the `permitlisten` ports and the forced command itself, reading the ports from the policy. Extend the D6/D8 tier1 criterion to check that a printed line without `restrict` is refused or rewritten.

### Refusal

none

When a refusal is named, the round is re-judged before the recorded answer acts while budget is left.
An `accept` passes the round over every BLOCKING finding listed once a judgment is admitted, except that over a CONTINUE or CIRCLING verdict an open BLOCKING ledger entry of another class holds it: the round then runs another round, or inside the soft-cap window escalates again with cause budget, which no automatic accept passes. An `accept` at or past the hard cap halts the run if the refusal still holds at the budget.
While the settlement table's verdict for an accept at the task's `beam.autonomy` is `held`, at `full` and at a level that cannot be read, the accept verb refuses a round that holds an open BLOCKING ledger entry of any class, a red live gate or an input that could not be read.
A `continue` runs another round whose fresh reviewers re-review the artifact, so a listed BLOCKING finding reaches that round's fixer only if they raise it again.

### Way forward

Record the answer with `lym loom decision add farm-own-boundary`.
The verbs that record the segment's outcome:

- `lym loom circling continue farm-own-boundary` for a round over the amended record
- `lym loom circling accept farm-own-boundary` to proceed

After a circling verb, resume the run with `lym loom resume`.

What a ledger entry's `design-wrong` and `mechanical` tags mean is defined in `/home/knatte/Code/loomyard-LYMHUB/_bolt/_lym/stencils/bouncer/bouncer-template-judge.md`.

## Materials

Read these before you decide anything:

1. The arbiter attempt's `envelope.json`, when your parent session names one: read it first, since the arbiter already judged the review materials by its own rule and its `question` is what you answer.
2. The round's review at `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary/_lym/reviews/discussion/round-1-review.md`.
3. The round's ledger at `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary/_lym/reviews/discussion/round-1-bouncer-ledger.md`.
4. The judge's verdict at `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary/_lym/reviews/discussion/round-1-bouncer-verdict.md`.
5. The decision record at `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary/_lym/discussion/decision-record.md`, when it exists.
6. The support log `support-log.md` in the decision record's directory, read when the definition below needs its `## Interview`.

The run's worktree is `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary`.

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

1. Record the operator decision you applied, citing where it is recorded, with `lym loom decision add farm-own-boundary --by parent --title … --decision … --rationale …`, run in `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary`, when the decision record exists; never record with `--by operator`.
   Without a decision record, name the applied decision and its source in your report back to your parent session instead.
   When the verb refuses because the task's scope is closed, name the applied decision and its source in your report back instead,
   and handle each decision finding as the cause detail says for a closed scope.
2. On the ground of the operator decision you applied, record the segment's outcome with exactly one of:
   - `lym loom circling accept farm-own-boundary` ends the segment unconverged on this round.
     The segment passes with its open findings, recorded as unconverged.
   - `lym loom circling continue farm-own-boundary` runs one more round.
3. Resume the run with `lym loom resume` in `/home/knatte/Code/loomyard-LYMHUB/farm-own-boundary`.

Otherwise record nothing and report back to your parent session, which asks the operator.
The run stays `awaiting`.
