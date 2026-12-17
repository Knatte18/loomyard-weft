# Cut internal/gatecli test cost in git calls, processes and sleep

`test-prune-heavy-followup-e53fa5` · Task · enhancement, testkit, gate

Depends on: [`lymnet-farm-layer`](design-lymnet-farm-layer.md)

`internal/gatecli`'s tests cost about 4 100 git calls, 4 200 processes and 23 s of sleep at tier 2,
by `lym gate report`'s `package_costs` on 2026-12-17.
Part of that is the package's farm tests, which move out with the lymnet farm layer.

Once that move lands, read the package's counts again,
and cut the tests that repeat coverage by merging, dropping or moving them to a later tier, as PATTERN-test-speed asks.
The sleep goes first: a test that waits on a timer waits on the event instead.

State the aim and the result in git calls, processes and sleep seconds, never in wall seconds.
No test is replaced by a recording, snapshot or replay of git, a hub or a repository (PATTERN-test-stand-ins).
