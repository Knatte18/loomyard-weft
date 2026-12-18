# Build pairs into hubforge templates once per test binary

`hubforge-pair-templates` · Task · enhancement, testkit, fabric, gate · running · Discussion-Bouncer

Decision record: [Sketch](decision-hubforge-pair-templates.md)

## Seen

`docs/research/test-git-call-sources.md`: across seven git-heavy test packages
(`fabricengine`, `battencli`, `boardengine`, `pairteardown`, `fabriccli`, `beamcli`, `landingshed`),
fixture setup ran 28,497 of 54,578 git processes, 52 percent.
Most of it is a pair built per test through `fabricengine.Add`, 19,828 processes, 36 percent of all their git.
The study recommends one restructure of the shared fixture code, not one per package.

## Aim

Tests get a copied hub that already holds the pairs, anchors and options they need,
built once per test binary by `internal/hubforge` through the repository's real code,
in place of a copy followed by `AddPair` or `AddPairWith`.
The same goes for hubs from `NewOneRepoHub` and `CloneSecond`.
A copy of a template the same binary built is a real hub, which `pattern/PATTERN-test-stand-ins.md` allows;
no test replaces git, a hub or a repository with a recording, a snapshot or a replay.

## What Discussion settles

- How a package's tests are grouped by the hub they need, so that each template is shared by several tests;
  a template only one test copies saves nothing,
  as `internal/loomcli`'s move of pairs into templates showed (git 16,334 against 15,587 before).
- How a template declares its pairs and options, and how a test that changes a pair still gets one of its own.
- The order of the packages, and the steps the work splits into.
- The target per package in git calls, processes and sleep seconds from `lym gate report`'s `package_costs`, never in wall seconds.
