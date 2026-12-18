# Restructure the battencli and fabriccli tests after the hub templates

`batten-fabric-test-restructure` · Task · enhancement, batten, fabric, testkit · starting · Worktree-Create

Depends on: [`hubforge-batten-beam-board-fab`](design-hubforge-batten-beam-board-fab.md)

## Seen

The study `docs/research/test-git-call-sources.md` found that in `internal/battencli` and `internal/fabriccli` the code under test, not fixture setup, spawns the larger share of their tier2 git processes: 57 and 60 percent.
The hub template restructure in `internal/testkit/hubforge` cuts only their fixture share.

## Idea

Restructure each package's tests after `internal/loomcli`'s pattern, once the template restructure has landed:
group tests by the hub they need, fold repeated verb runs into a few broad tests, and count again with `internal/testkit/costkit`'s `-costkit.git-census` flags.
Plan it in steps, one package at a time, as the `internal/fabricengine` restructure was.

Operator decision 2026-12-18: the `-costkit.git-census` flags stay, so each restructure can repeat the count.

## fabriccli's target
hubforge-batten-beam-board-fab moved its D7 target for `internal/fabriccli` here (decision added after its Discussion, 2026-12-18): fabriccli's tier2 git calls fall by the target that run's record set, at least half of it from the measured fall alone.
Its pair builds sit in single-test scenarios, such as `TestCommand_RemoveScenario` and the anchor test's pair-move group, so this restructure reorders or splits those scenarios to share hubs.
