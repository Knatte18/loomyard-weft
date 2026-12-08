```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1–F8) through the fix-proposal lens.

**MEDIUM: F5's way forward names the key the operator should leave alone**
- Changed text: `internal/hardenshed/campaign.go`, the harness refusal now calls `in.refuseKey("substrate", ...)`.
- Case: a task's run_settings set `substrate: harness` and no `harness`. The refusal says "hardener.harness names no command", then gives the way forward `run "lym config hardener --layer local --set substrate=&lt;n&gt;" ...` (from `reviewbudget.Route`'s local branch).
- An operator who follows it literally rewrites `substrate` and gives up the harness campaign. The fix they need is `--set harness=&lt;command&gt;` in that same layer.
- Hub-file case: the operator wrote `substrate: harness` in the hub file. The way forward becomes `run "lym config hardener --set substrate=&lt;n&gt;" from the prime`, which again names the wrong key.
- The proposal fixes which layer the write goes to, but breaks which key it names. `Route` builds its text from the key it routes, so no call to `Route` with a single key gives both the substrate's layer and the `harness` key.
- A sound change: route by `substrate` to find the layer, then rewrite the key in the returned text. Or state the needed key in the detail, for example "set hardener.harness in the layer that chose the harness substrate".
- Evidence: `internal/reviewbudget/reviewbudget.go` Route, whose local, worktree and hub-wide branches each format `--set %s=&lt;n&gt;` with the routed key. The test row `HarnessSubstrateNamingNoCommand` now pins `ROUTE(substrate)`.

**LOW: F1's generic suite-file sentence drops the lym-hub campaign's concrete pointer**
- Changed text: `contracts/recipes/hardener-recipe.yaml` fix-row instructions, "When the repository keeps a suite file for the module, extend it ... keep its coverage check green".
- Before, a lym-hub campaign's fixer was told the exact place (`tools/sandbox/SANDBOX-&lt;MODULE&gt;-SUITE.md`) and the check ("the sandbox coverage test").
- The review allowed moving the lym-specific form into `lymHubBrief`. The fixer took only the generic rewording, and `lymHubBrief` (`internal/hardenshed/substrate.go`) does not mention the suite files.
- Result: lym's own campaigns, the default substrate, now have to find where suite files live and which check covers them.
- Evidence: the old recipe text quoted in the review's F1 fix, and the `lymHubBrief` text in `substrate.go`, which has no suite line.

No findings on F2, F3, F4, F6, F7 or F8.
- F2's trimmed subtest failed under the lym-hub brief break.
- F3's row failed with the check disabled, which also confirms the null-merge premise.
- F4's "by default" matches the template default `lym-hub` (`TestLoadConfig` defaults).
- F7: the remaining `LiveTierSubstrateSkipsTheTierTestCheck` and `HarnessSubstrateNamingNoCommand` rows catch an inverted harness check.

I made no further tool calls and created no throwaway repositories.
