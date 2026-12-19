# Cut the hub builder and boardengine production git calls

`boardengine-git-calls-rest` · Task · enhancement, testkit, board · draft

internal/boardengine still runs 4,090 tier1 git calls after boardengine-broad-flow-tests (from 5,382).
The run's census: 2,046 by the code under test, 543 by hub template builds, 539 by the fixtures of the shared eight-pair reconcile hub.

Work:

1. Cut the git calls of the shared hub builder (template builds, the reconcile hub fixtures), which every test package that builds hubs pays.
2. Batch or move in process the git calls boardengine itself runs, as df347ad19 did for config and remote reads.

Measure with `lym gate report`'s package_costs row.
