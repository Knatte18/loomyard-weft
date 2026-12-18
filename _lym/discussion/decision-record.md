## Goal

```markdown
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
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): Measurement calls and targets for the battencli and fabriccli restructure

Decision: fabriccli's target is the one hubforge-batten-beam-board-fab's D7 set: its tier2 git_calls fall by 500, at least 250 of it in the measured before and after runs, the rest from per-test census counts. Allowed calls, one at a time in the foreground: (1) a before run on the base, lym gate test --tier 2 --no-carry ./internal/battencli ./internal/fabriccli, with no --host, so it goes to the farm by the timed-host rule; (2-3) one git census per package on the base with --host local, since the census file must land in this worktree; (4) the after run on the final change, as call 1; (5-6) one census per package on the after tree, as calls 2-3, only if fabriccli misses its target. At most 2 repeats in all, only for a run the timed-host rule or a flaky failure voids: 8 calls at most. battencli gets no target: restructure it and report its before and after git_calls in the change description.

Rationale: git_calls counts do not depend on the host, so the farm-first rule holds for the before and after runs and keeps Neve unloaded; a census writes its file into the calling tree, so only the census calls run local. The target comes from the run whose D7 moved fabriccli here, and battencli's fall already met its own target in that run.

### Added after Discussion (parent, 2026-12-18): After run moves to the final tree

Decision: The after run counts only on the final change. Allowed: (a) one new after run on the final tree, lym gate test --tier 2 --no-carry ./internal/battencli ./internal/fabriccli with no --host, replacing call 4's figures; (b) one fabriccli census on that tree, --host local, replacing call 5. Seven calls in all, within the cap of 8; no further after runs. If fabriccli still falls less than 250 in the measured runs, report the miss with the census counts in the change description.

Rationale: A commit after call 4 made its tree no longer the final change, so its figures no longer measure what lands; two calls inside the cap cost less than landing a target no one measured.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-5f950f -->
- Ruled by parent on 2026-12-18, on finding F1: Accept the gap: battencli gets a before/after report with no target, as decided at #9427; task battencli-code-share-restructure carries its restructure
  Follow-up work outside the run, filed as the board note battencli-code-share-restructure.
<!-- /lym:ruling parent-5f950f -->

<!-- lym:ruling arbiter-r2-d673d8 -->
- Ruled by arbiter on 2026-12-18, on finding F9, at round 2 at Code-Bouncer of run batten-fabric-test-restructure: Keep the 9c7c8085e after figures (no new after run, per the record entry 'After run moves to the final tree'). Reword docs/research/test-git-call-sources.md (outcome), docs/research/README.md (index entry) and _lym/landing/summary.md (Measured git processes) to say the after run measured tree 9c7c8085e, not the final tree. They must also say that later commits restored the \`remove\` run in PushAndUnwireATaskPair, which the before run also counted, and moved the dobby readings test onto a template copy, and that no run measured either, so fabriccli's fall on the tree that lands is somewhat below 321.
<!-- /lym:ruling arbiter-r2-d673d8 -->
