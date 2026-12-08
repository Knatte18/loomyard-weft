---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The fix row now names the deploy step of the charter's `## Substrate` section, the charter's substrate for neighbour drives, a generic suite file and the overview and PATTERN.md only where the repository has them. The review row's tool-use comment names the substrate's state. The rubric's re-drive, billed-tier, second-instance and scope-across-instances wordings all landed. The lym-specific suite-file sentence moved into lymHubBrief in internal/hardenshed/substrate.go."
  - id: F2
    status: resolved
    answer: "The subtest asserts only the Go-filled `src` and the harness command, and the absence of `lym harden`, `.dev-bin` and `lym fabric`. lymHubBrief holds `lym harden sandbox new` and `.dev-bin`, so a lym-hub brief rendered for the harness config would still fail it."
  - id: F3
    status: resolved
    answer: "LoadConfig re-checks the resolved cfg.Substrate against substrates after checkValues and refuses it through substrateRefusal and the same reviewbudget.Route block. reviewbudget's holdingLayer probe uses configengine.MovedKeyIn, whose nodeAt returns a node for a null scalar, so the way forward routes to the layer holding the null. TestLoadConfig/SubstrateNull pins it, and lym gate test ./internal/hardenshed ./internal/shedrecipe passed at tier0."
  - id: F4
    status: resolved
    answer: "docs/overview.md's hardener entry now says the module runs on the substrate `hardener.substrate` names, lym sandbox hubs by default, and qualifies `lym harden sandbox new` as the `lym-hub` substrate's."
  - id: F5
    status: resolved
    answer: "CheckCampaign refuses an empty harness through in.refuseKey(\"substrate\", ...), and the detail tells the operator to set hardener.harness in the layer that sets hardener.substrate or to choose another substrate there, which matches the route's substrate write."
  - id: F6
    status: resolved
    answer: "envkit.go's hardenCampaign sets Substrate to hardenshed.SubstrateLymHub."
  - id: F7
    status: resolved
    answer: "TestCheckCampaign keeps only LiveTierSubstrateSkipsTheTierTestCheck for the non-lym-hub branch."
  - id: F8
    status: resolved
    answer: "TestCampaignSeedBrief's harness row keeps wantSubs alone; the commit carries a Loosened-Check trailer naming the covering shedrecipe subtest."
---

This round re-checked the eight prior findings against the fix commits and the files `round-2-changes.md` lists, and walked the three focus questions.
`lym gate test ./internal/hardenshed ./internal/shedrecipe` passed at tier0: 1060 passed, 0 failed, 2 skipped.

## Focus answers

- **Lym-only text for a harness or live-tier campaign.**
  In `contracts/recipes/hardener-recipe.yaml`, both harden stencils and the overview's hardener entry, every remaining lym verb, sandbox hub or `.dev-bin` reference now sits in `lymHubBrief` or is qualified as the `lym-hub` substrate's.
  The rubric's "Go's own live gate" and "the billed tier" name lym's own gate machinery, which runs for every hub, so they hold on any substrate.
  Lines the diff did not touch, such as the fan-or-cluster ban exception in the seed, stay outside this round.
- **A substrate reaching the seed render invalid.**
  A missing key resolves to the template's `lym-hub`; a value outside the three and an empty string are refused by `checkValues`; a null is refused by LoadConfig's re-check.
  `withHardenBudget`'s fallback config is decoded from the template and never reaches SeedBrief, and the shared envkit fixture now sets `lym-hub`.
  Each refusal routes through `reviewbudget.Route` by the layer holding the key, null included.
- **Tests.**
  The shedrecipe subtest no longer pins stencil prose.
  The lym-hub brief rendered for a non-lym substrate is still caught twice: by TestCampaignSeedBrief's live-tier row and by the shedrecipe subtest's absence checks.

## Rejected

- CheckCampaign skips the tier-test check by substrate, not by the hub's language.
  `impactset.HoldsTierTest` counts any unmarked Go test as running in every tier, so the check is sound for any Go repository and wrong only for a non-Go one.
  On a `live-tier` campaign over a Go repository it drops the guard that the live gate has a test to run.
  This is at most MEDIUM, and an incremental round raises new findings at BLOCKING only.
- `_lym/landing/summary.md` still describes assertions the F2, F7 and F8 fixes removed: the harness row's absence checks, the shedrecipe subtest's `sandbox hub` and `lym selfreport` checks, and a harness tier-skip row.
  The file is not among the changed files, the claims are not BLOCKING, and the recipe's Describe step rewrites the description from the final diff.
