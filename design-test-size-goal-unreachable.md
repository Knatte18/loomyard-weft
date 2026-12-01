# Test-diff size goal unreachable under the plan's own keep list surfaces only in a code fix round

`test-size-goal-unreachable` · Note · enhancement, burler, stencil

Imported from [issue #330](https://github.com/Knatte18/loomyard/issues/330).

## What happened

A code review finding in round 1 asked for a clearly net-negative test diff.
It also required keeping every core test row per verb and every engine test that the plan cards named as staying.
Those constraints left only a few duplicate cases to cut, so the fixer could not reach the target.
Most of the fix round went into reading engine tests to establish that.

## Why it is abnormal

The size target conflicted with what the plan itself required to stay, and the conflict first showed in a fix round, where the fixer cannot resolve it.

## What to do

Check a test-size goal against the cards at plan time, for example with a line budget per part or with fewer tests named as staying.
Have plan review flag a size goal that the named survivors make unreachable.

Provenance: task `fabric-core-pull-replay`, note `burler-code-r1.md`.
