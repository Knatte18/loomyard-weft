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
