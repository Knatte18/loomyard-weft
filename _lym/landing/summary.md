# Make queued landings gate again less often, and fix the landed commit

A queued run had to merge the moved parent and run its landing gate again when another run landed alone ahead of it,
or when a farm outage made the lock holder halt.
This change narrows those cases, spares a fixer turn for a failure that a newer parent may already mend,
and reports the right landing commit.
A queued run can still be overtaken by a run that joins during a wait, by a wait that ends early,
by a run whose process ends during an outage, and by the lone landings named below.

**Runs that can only land alone wait their turn.**
A landing that merges or drops a pull request, or holds a fixer change no gate pass judged,
frees the parent lock and waits for the runs already queued to land.
- It waits once per process and once more after each fixer session, and not for runs that join later.
- The wait ends early on a pause, or when the parent lock stays free past the batch wait and a two-minute grace.
- Its queue entry has the outcome `failed` meanwhile, so no batch takes it and two such runs never wait for each other.
  A pull-request landing gets a queue entry for this.
- With no pull request to merge or drop, a run whose outcome is `failed` with no fixer change, or `conflict`,
  still lands alone without waiting.

**A farm outage keeps the lock.**
A gate under the parent lock that fails with no failed run is called again, with the lock held, until a call judges code.
This covers a batch's chain, a bisection prefix and a run gating alone.
The pause doubles from two to fifteen minutes, the orchestrator gets one notice, and no fixer attempt is spent.
- There is no cap, so the parent branch stays locked for as long as the outage lasts.
  A refusal that leaves only an error envelope and that time does not mend, repeats the same way until someone acts.
- A pre-verify's gate, which holds no lock, is still dropped.
- The gate after a fixer's turn still halts on a farm fault, and `no-failing-run` now names only that halt.

**A moved parent is merged before a fixer works.**
When a landing gate fails and the parent has moved since the gated merge,
the run merges the parent and gates again before a fixer starts or gets another turn.
This spends no attempt and happens at most `movedMergesBeforeFixer` times in a row.
An entry with no attempt left still halts without that merge.

**A run reports its own landing commit.**
The landing record now keeps `first_tip`, the task branch's tip from before its first merge-in,
and only a landing commit that tip holds is taken for an earlier run's.
A record without `first_tip` falls back to `kept_tip`.

## Check by hand

- A landing queue that cannot be read now ends the call in an error, where the run used to land alone
  (`othersQueued` in `internal/landingshed/finalize_queue.go`).
  Neither a batch nor a wait can be formed from a queue that cannot be read.
- A fixer change that still fails the gate while the parent has moved is recorded as a commit range
  and counted against the size and kind caps later, without the parent's commits
  (`carryFixerChange` and `judgeFixerChange` in `internal/landingshed`).
- No fix review or new fixer session starts between such a turn and the merge of the parent
  (`runFixer` in `internal/landingshed/finalize.go`).
- A run cancelled while it waits behind queued runs leaves its `failed` queue entry,
  so a later run with the same slug would land alone.

## Merge danger

**Door:** one-way
**Blast radius:** landing
