---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The null check runs in LoadConfig as proposed, but the refusal text moved into a shared substrateRefusal helper that checkValues calls too, and the new check feeds the existing route block instead of duplicating it, so both refusals share one text and one way forward."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Routed by substrate as proposed, but the message text changed too: the route's write names the substrate key, so the detail now adds that hardener.harness is set in the layer that sets hardener.substrate, or another substrate is chosen there. The fix-proposal self-check showed that the unchanged text sent the operator to rewrite substrate."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- **F1** (2f026fdc5, 2329acda5): reworded the fix row's sandbox-hub and suite-file sentences and the review row's tool-use comment in `contracts/recipes/hardener-recipe.yaml`.
  In `contracts/stencils/harden/harden-rubric-review.md`, reworded "against the sandbox", "tier-3 test", "second-hub run" and "across hubs" as the review proposed.
  After the self-check, `lymHubBrief` in `internal/hardenshed/substrate.go` gained the lym-specific suite-file line, `tools/sandbox/SANDBOX-<MODULE>-SUITE.md` and the sandbox coverage test, which the review offered as the alternative.
  A repo-wide grep finds no other copy of the removed phrases.
- **F2** (2ad153af2): trimmed the subtest to `` `src` ``, the harness command, and the absence of "lym harden", ".dev-bin" and "lym fabric".
  The commit carries a Loosened-Check trailer.
  Red-checked: with the harness case of `substrateBrief` rendering the lym-hub brief, the subtest failed on the command and on all three lym strings.
- **F3** (0f14a259c): LoadConfig refuses a resolved substrate outside the known set, through the same route and `lym loom resume` tail.
  Added the `SubstrateNull` row to TestLoadConfig.
  Red-checked: with the new check disabled, the row failed with "LoadConfig() = _, nil".
  That also confirms the review's unverified premise: a null in the hub layer replaces the template's value in the merge.
- **F4** (acdba29f3): reworded both sentences in the overview's hardener entry as proposed.
- **F5** (bed42e1af, 3f0004d70, 435828928): the harness refusal routes by `substrate`, and its detail names the harness write in that layer.
  The `HarnessSubstrateNamingNoCommand` row wants `ROUTE(substrate)` and the new detail.
  Red-checked twice: routing by `harness` failed the row on `ROUTE(substrate)`, and the old detail failed it on the new text.
  3f0004d70 reflows a comment that the comment-lint flagged after bed42e1af had already been committed.
- **F6** (0c8c2ecf5): added `Substrate: hardenshed.SubstrateLymHub` to envkit's `hardenCampaign`.
- **F7** (bed42e1af): deleted the `HarnessSubstrateSkipsTheTierTestCheck` row.
- **F8** (a24d7dc57): dropped the harness row's `wantAbsent` and renamed it `AHarnessSubstrateNamesItsCommand`.
  Red-checked: with the lym-hub brief in place of the harness brief, the row failed on its `wantSubs`.

The tier0 gate over `./internal/hardenshed`, `./internal/shedrecipe` and `./internal/testkit/envkit` is green after the last change.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: the lym-hub fixer lost the suite-file path. Fixed in 2329acda5 (lym-hub brief line). It duplicates the fix-proposal LOW below.
- fix-proposal, MEDIUM: F5's way forward names the substrate key, not harness. Fixed differently in 435828928, as a detail that names the harness write, since `Route` builds its text from the one key it routes.
- fix-proposal, LOW: the F1 suite-file pointer was dropped for lym-hub campaigns. Fixed in 2329acda5.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
