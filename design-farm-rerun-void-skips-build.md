# A build refusal rerun on local slots turns void after buildDone, so a later SharedBuild tier runs without its build

`farm-rerun-void-skips-build` · Note · bug, gate, farm

## Seen (budget-finding-farm-draining, Code-Review round 2, seen but not raised)

`rerunOnLocalSlots` turns a build refusal into a void cause after `runBuild` has set `buildDone`.
A later `SharedBuild` tier would then run without the build instead of being reported blocked.
The reviewer's reading, not re-checked.

## Idea

Confirm the path with a test; when it holds, keep `buildDone` unset on a refused build, or report the later tier blocked.