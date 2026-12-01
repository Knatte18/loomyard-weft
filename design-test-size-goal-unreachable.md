# Test-diff size goal unreachable under the plan's own keep list surfaces only in a code fix round

`test-size-goal-unreachable` · Note · enhancement, burler, stencil

## Seen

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

## Idea

- Check a test-size goal against the cards at plan time, for example with a line budget per part or with fewer tests named as staying.
- Have plan review flag a size goal that the named survivors make unreachable.
- Route a size requirement of this weight to a plan card, with a stated rule for when a cheaper tier test replaces a hub test, instead of a review fix.


## From issue #360

Imported from [issue #360](https://github.com/Knatte18/loomyard/issues/360).

## What happened

A task carried a requirement that it reduce the test code it touches.
The test code grew instead.
The implementer noted the growth in the run's journal while executing the plan, but nothing acted on it before code review.

The code review raised it as a finding whose `fix` opened with `site not found —`: the location named one file among those carrying the growth, and no deletion candidate was named or verified.
The fix step requires every finding to be fixed, so the fixer had to find enough safe deletions itself.
That took three search subagents and was the largest cost of the fix round.
The resulting reduction was about 1 percent below the base.

## Why it is abnormal

A requirement on an aggregate, such as a net line count, reaches the most expensive step of the run with no candidates and no target.
The review format permits `site not found`, so the whole search moves to the fixer, which also has no measure of when the finding is fixed.

## What to do

- Check an aggregate requirement like this before code review, at the card or plan-verify level, so the implementer who knows the new tests does the cut.
- Or have the review stencil require a finding of this kind to name deletion candidates and a measurable bar, or classify it as a decision for the parent when it cannot.

Provenance: task `fabric-core-records-guards`, note `burler-code-r1.md`.
