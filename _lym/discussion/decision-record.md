## Goal

```markdown
Makes plan review check each card against the facts and rules that govern it,
and makes the plan fix loop hand a finding it cannot close, or a ruling that recasts cards, to the parent or to Plan-Write instead of spinning.

## Plan review passes cards that misstate a file's contents or conflict with overview decisions and PATTERN files

### Seen

An approved plan held cards that stated something false about the code, or conflicted with a rule binding the same work.
No plan stage or card gate caught them; implementers follow the card, so the fault landed in the code (issues #329, #339).

- A card said a test file held only the rows moving elsewhere, so the file could go.
  The file also tested an unexported rendering helper that the new location cannot reach.
  Those rows were dropped with the file, and the helper's output format was left with no direct test: coverage was lost silently.
  (task `fabric-core-pull-replay`, note `06-replay-classification.md`)
- A card told the implementer to put asserting helpers in a testkit package.
  `PATTERN-test-isolation` says a kit asserts nothing beyond its own setup, and its named exceptions do not include that kit.
  The card was followed.
- A card's test removals conflicted with a decision in the plan overview that every engine branch fed by a core rule keeps a test.
  The implementer followed the card, and some branches were left with no test at the hub level.
- A card stated that a test row needed only a narrower setup, judged from what its effect check read.
  The row's other checks also covered what the narrower setup changed, so a check had to be loosened.
  (task `fabric-core-add-clone`, notes `03-fabric-test-imports.md`, `webster-master.md`)

### Idea

Plan review checks each card against the facts and rules that govern it:

- the overview decisions and the PATTERN files that govern the paths the card touches;
- what a file or test the card deletes, empties or narrows actually holds.

When a card deletes or empties a test file, plan writing lists every test in it with where each one goes,
and plan review or the card gate compares that list with the file.

## Plan fix loop re-defers a carried finding the fixer cannot close

Imported from [issue #337](https://github.com/Knatte18/loomyard/issues/337).

The plan review/fix loop cannot close a finding that carried over from an earlier round, and it repeats the same deferral every round.

What happened: in the Plan-Burler-Fix step, a finding carried from round 2 into round 3 offered two resolutions.
One needs simulation readings from a driver; the other needs a new entry in the run's decision record by the parent.
Both lie outside the fixer's write surface.
The fixer prompt forbids messaging the parent about the review except to flag a ruling, so the fixer cannot request the decision either.
Round 2 deferred the finding, and round 3 deferred it again without changing anything.
The history shows Plan-Burler-Review, Plan-Burler-Fix and Plan-Bouncer routing "stuck" repeatedly, round after round.

Why this is abnormal: a finding that needs a parent decision has no path to the parent, so the loop spins until some other limit stops it, and each round costs a review and a fix invocation with no change.

What to do: give the fixer a way to hand a carried finding that needs a parent decision or out-of-surface work to the parent (for example a creel request that is not treated as flagging a ruling), or have the loop escalate when a finding carries over unchanged across rounds instead of re-running review and fix.

Provenance: task `frosk-scorecard`; notes `burler-plan-r3.md`, `loom-halt-2.md` (history of repeated Plan-Burler-Review / Plan-Burler-Fix stuck entries).

## A mid-round parent ruling turns a plan burler fix round into a plan rewrite

Imported from [issue #331](https://github.com/Knatte18/loomyard/issues/331).

### What happened

During a plan review fix round (round 1), the parent's ruling on one finding arrived while the other findings were being validated.
The ruling changed the design shape of several cards.
Most of the round went into redesigning those cards from the engine code instead of fixing the review's findings,
and fixes for other findings had to be rewritten into the new card text.
The fixer's self-check then caught two design faults that the rewrite introduced, one of them a deadlock.

### Why it is abnormal

A burler round is sized for fixing findings, but here it carried a plan rewrite.
The rewrite got the fixer's self-check where a fresh plan would have gone through plan writing.

### What to do

When a ruling recasts several cards, route the run back to a fresh Plan-Write pass instead of finishing it inside the burler round,
or give the fixer a way to ask for that.

Provenance: task `fabric-core-pull-replay`, note `burler-plan-r1.md`.

## Test-diff size goal unreachable under the plan's own keep list surfaces only in a code fix round

### Seen

A test-size requirement raised as a code review finding in a fix round conflicts with what the plan itself requires to stay, and the conflict first shows in that round, where the fixer cannot resolve it (issues #330, #344).

- A round-1 finding asked for a clearly net-negative test diff.
  It also required keeping every core test row per verb and every engine test that the plan cards named as staying.
  Those constraints left only a few duplicate cases to cut, so the fixer could not reach the target.
  Most of the round went into reading engine tests to establish that.
  (task `fabric-core-pull-replay`, note `burler-code-r1.md`)
- A round-1 finding asked for a net cut of about 1400 test lines inside a fix round, and listed duplicates covering only a small part of that.
  The fixer judged the rest case by case.
  Its self-check found several cuts that had removed coverage, and after restoring them the net shrink was far below the requirement.
  Work of this size has no stated replacement rule or card structure in a fix round.
  (task `fabric-core-add-clone`, notes `burler-code-r1.md`)

### Idea

- Check a test-size goal against the cards at plan time, for example with a line budget per part or with fewer tests named as staying.
- Have plan review flag a size goal that the named survivors make unreachable.
- Route a size requirement of this weight to a plan card, with a stated rule for when a cheaper tier test replaces a hub test, instead of a review fix.

### From issue #360

Imported from [issue #360](https://github.com/Knatte18/loomyard/issues/360).

#### What happened

A task carried a requirement that it reduce the test code it touches.
The test code grew instead.
The implementer noted the growth in the run's journal while executing the plan, but nothing acted on it before code review.

The code review raised it as a finding whose `fix` opened with `site not found —`: the location named one file among those carrying the growth, and no deletion candidate was named or verified.
The fix step requires every finding to be fixed, so the fixer had to find enough safe deletions itself.
That took three search subagents and was the largest cost of the fix round.
The resulting reduction was about 1 percent below the base.

#### Why it is abnormal

A requirement on an aggregate, such as a net line count, reaches the most expensive step of the run with no candidates and no target.
The review format permits `site not found`, so the whole search moves to the fixer, which also has no measure of when the finding is fixed.

#### What to do

- Check an aggregate requirement like this before code review, at the card or plan-verify level, so the implementer who knows the new tests does the cut.
- Or have the review stencil require a finding of this kind to name deletion candidates and a measurable bar, or classify it as a decision for the parent when it cannot.

Provenance: task `fabric-core-records-guards`, note `burler-code-r1.md`.

## A decision record can assign a run a hub-wide config write that its task session is refused

Imported from [issue #336](https://github.com/Knatte18/loomyard/issues/336).

### What happened

A run's decision record told the run itself to apply a hub-wide gate setting with `lym config gate --set`.
A Code-Review blocking fix asked for the same write.
The verb refused it, because `gate` is a hub-wide module and the write came from a task session:

> a hub-wide config write is refused from the task session <strand>; way forward: the operator or the hub orch runs the write from the prime worktree

The refusal text is quoted from `internal/configcli/hubwide.go`.
The fixer could only defer the one blocking finding to the parent.

### Why it is abnormal

The write guard is working as designed.
The defect is that lym let a decision assign the run a step the run is never allowed to perform.
The record was approved, and the mismatch surfaced only at code review, as a blocking finding that no agent in the run could resolve.

### What to do

A decision that hands a hub-wide config write to a run should name the hub orch or the operator, working from the prime worktree, as the one that applies it.
Candidate places to enforce this:

- the guidance for the steps that write and review the decision record and the plan, which should state that a task session cannot write a hub-wide module (the list is in `lym config --help`);
- the review guidance, so a reviewer routes such a finding to the parent instead of asking the fixer to run the verb.

Provenance: task `gate-test-parallel-12`, note `burler-code-r1.md`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - orch-no-rule-for-fixer-plan-write-handback (class consistency, severity MEDIUM, open in rounds 1)
  - stalemate-route-names-verb-code-review-refuses (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
