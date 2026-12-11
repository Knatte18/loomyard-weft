verdict: fixed

## Parent changes

## Fixes

- 064f6c090 — claudeengine: `engineWith` wrote the empty `claude.binary` into the temp anchor's worktree layer; tests that then set a board (`TestPrepare_AppendsStandingPassages`, `TestPrepare_CreelMailHookFollowsTheBoardDirectory/InAHub`, `TestOpenLaunch` rows) failed on the new worktree-layer refusal. The helper now drops the empty binary as it already drops the empty account letters.
- 37b532635 — loomcli: the providerless and stub-provider smoke hub templates seeded whole module configs (`reed.buttons`, `claude.binary`, `shuttle.tenting`) into the prime's weft, so every pair forked holding them as its tracked worktree layer and every verb failed on its config load. They now seed the Bolt checkout and push the commit, through a new `seedPushedBoltConfig` helper; fixes every listed loomcli failure.
- aec74b79c — battencli: `TestBattenIntegration_CommandRowsIgnoreACommandSetInTheTasksTrackedLayer` asserted the old ignore-and-warn behaviour, which the decision record replaces with a refusal on load. The step now asserts the refusal names the key and its unset, and that no command runs; it moved into the `CommandRows` group as `CommandRows_RefuseACommandSetInTheTasksTrackedLayer`. The commit carries `Loosened-Check` lines for the two removed assertions.
