```yaml
lens: code-tests
outcome: reported
```

**Lens: code-tests — per critical behaviour, the test that pins it**

| Behaviour | Pinning test |
|---|---|
| Template default `substrate: lym-hub` keeps existing campaigns unchanged | `TestLoadConfig` — `defaults` now holds `Substrate: "lym-hub"` (internal/hardenshed/config_test.go:42) |
| Unknown `hardener.substrate` refused, naming key and way forward | `TestLoadConfig/SubstrateNotAKind` (config_test.go:62 in diff) |
| `harness` substrate with empty/blank `hardener.harness` refused before any round | `TestCheckCampaign/HarnessSubstrateNamingNoCommand` (campaign_test.go:47) |
| On `lym-hub`, a package with no live-tier test still refused (the gating must not leak) | `TestCheckCampaign/PackageHoldsNoTestOfTheLiveTier` (campaign_test.go:102) — base config now carries `Substrate: SubstrateLymHub`, so inverting the new `!=` fails it |
| Tier-test check skipped on `harness`/`live-tier` | `TestCheckCampaign/HarnessSubstrateSkipsTheTierTestCheck`, `/LiveTierSubstrateSkipsTheTierTestCheck` (campaign_test.go:52, :60) |
| SeedBrief renders module paragraph + substrate paragraph; only lym-hub names sandbox verbs | `TestCampaignSeedBrief` rows (campaign_rows_test.go in diff) |
| The answer key's I4: seed runs end-to-end on a non-lym repo | `TestHardenRoundKey/BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym` (internal/shedrecipe/entries_harden_test.go, new subtest) |
| New keys classified | `TestModules_EveryTemplateKeyClassified` (internal/configreg/configreg_test.go:243) |

No critical behaviour the diff adds is left unpinned.

**Findings**

1. **MEDIUM — design** — `internal/shedrecipe/entries_harden_test.go` (subtest `BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym`)
   Summary: the subtest pins static stencil prose, which `pattern/PATTERN-test-speed.md:336-340` forbids ("No test pins a stencil's static prose"): it requires "`## Substrate`" (a heading in harden-template-seed.md's static text) and "# Hardener rubric" (the rubric stencil's heading), and requires "sandbox hub" and "lym selfreport" absent — strings that only ever came from the rubric stencil's static text, not from Go.
   The licensed part is the Go-filled values: "`src`", the harness command, and the absence of "lym harden", ".dev-bin", "lym fabric" (SeedBrief is the only Go source of those).
   "# Hardener rubric" could be argued as a Fill round-trip witness and the absence list as "a rule across a stencil family", but neither reading covers "## Substrate" or "sandbox hub", and the absence list is an ad-hoc sample, not that rule — harden-rubric-review.md:171 still says "Re-drive each prior round's fixes against the sandbox" and the test passes.
   Fix: keep the Go-filled assertions (package, harness command, absence of the lym-hub brief's verbs) and drop the static-prose ones ("# Hardener rubric", "`## Substrate`", "sandbox hub", "lym selfreport"); if the rubric's presence matters, assert it via a marker/Fill round-trip rather than heading text.
   (Handler note: the constraint rule in instruction 1 says every violation of a listed PATTERN entry is BLOCKING; weigh accordingly.)

2. **LOW — design** — `internal/hardenshed/campaign_test.go:52-66`
   Summary: `HarnessSubstrateSkipsTheTierTestCheck` and `LiveTierSubstrateSkipsTheTierTestCheck` pin the same branch (`cfg.Substrate != SubstrateLymHub` at campaign.go:73); neither can fail without the other.
   Fix: keep one row (the `live-tier` one, which needs no harness command).

3. **LOW — design** — `internal/hardenshed/campaign_rows_test.go`, `TestCampaignSeedBrief` row `AHarnessSubstrateNamesItsCommandAndNoLymVerb`
   Summary: the new shedrecipe subtest drives SeedBrief on a harness substrate and asserts a superset (the command "the command `"+harness+"`", absence of ".dev-bin" and "lym harden"/"`lym ") of what this row asserts, except the literal "`harness`".
   Fix: drop this row's `wantAbsent` (or the row), leaving the harness case to the end-to-end subtest; keep the lym-hub and live-tier rows, which nothing else covers.

(Outside lens, for affected-set/correctness: `internal/testkit/envkit/envkit.go:827-833` builds `hardenshed.Config` without `Substrate`; any full-env test that reaches SeedBrief through that fixture would hit the new panic in `substrateBrief`.)

No throwaway repository created.

Tool calls:
1. grep of TestCheckCampaign row names and envkit/shedadapters users of the campaign and SeedBrief — context had only the diff's hunk of campaign_test.go, not the existing lym-hub tier-test row and the fixture's callers.
