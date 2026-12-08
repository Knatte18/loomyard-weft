```yaml
lens: code-scope
outcome: reported
```

**Lens: code-scope**

**Decisions (board entry `## Goal` Idea bullets; the record holds no `Added after Discussion` entries):**
- I1 — the substrate is the repository's own; the campaign names how a finding is driven; a lym sandbox hub is one such substrate.
- I2 — seed and rubric stencils name no lym verb unless the substrate is a lym hub; the charter writer reads the modules' public surface.
- I3 — the campaign check and `lym harden sandbox` stay as they are for a lym substrate.
- I4 — a test runs a campaign's seed against a repository that is not lym.

**Per change:**
- C1 `hardener.substrate`/`hardener.harness` keys (Config fields, ConfigSpec categories, checkValues substrate check, template.yaml lines, configreg_test key list) → I1.
- C2 `substrate.go` (constants, three briefs, `substrateBrief`) and `SeedBrief`/`moduleBrief` split → I1, I2.
- C3 `harden-template-seed.md` de-lymmed (`## Layouts` → `## Substrate`, public surface) → I2.
- C4 `harden-rubric-review.md` rewritten (deploy, drive, setups, clean substrate, "File no issue", generalised kill/coverage examples) → I2 (and I1 for the generalised examples).
- C5 `hardener-recipe.yaml` review/fix instructions name the substrate and its deploy step; header comment → I2 (the recipe is prompt text the round seats read).
- C6 `CheckCampaign` empty-harness refusal and tier-test check gated to `lym-hub` → forced by C1; keeps I3 for lym-hub (old path unchanged there).
- C7 `hardenshed/doc.go`, `shedrun/seed.go` comment → doc forced stale by C1/C2/C6.
- C8 `TestCampaignSeedBrief` rows, `TestCheckCampaign` rows, `TestLoadConfig` rows, campaign_test/entries_harden_test fixture updates → forced by C1/C2/C6.
- C9 `TestHardenRoundKey/BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym` → I4.

No change traces to no decision.

**Per decision:**
- I1 → C1, C2, C4.
- I2 → C2, C3, C4, C5 — partially; residual lym-only instructions remain (F1).
- I3 → kept: `lym harden sandbox` untouched; the lym-hub path through CheckCampaign is unchanged (campaign.go:73).
- I4 → C9.

**Findings**

F1 — MEDIUM — scope — `contracts/recipes/hardener-recipe.yaml` (Harden-Burler-Fix instructions) and `contracts/stencils/harden/harden-rubric-review.md`
Summary: I2 is only partly built — the prompts every substrate's rounds read still carry lym-hub-only instructions a harness or live-tier campaign cannot carry out.
Evidence: recipe fix row (HEAD text in context): "Drive the neighbours of each fix on a sandbox hub as well as its finding's scenario"; "When `tools/sandbox/` holds a `SANDBOX-<MODULE>-SUITE.md` … keep the sandbox coverage test green"; review row comment "the round reads the live report and the sandbox hubs' state". Rubric (HEAD text in context): "Re-drive each prior round's fixes against the sandbox"; "scope across hubs and worktrees"; "run one named tier-3 test at a time" (lym's tier name, which the recipe in the same diff replaced with "the billed tier"); judge's "Grade on evidence" "no second-hub run". The board entry's complaint is exactly that the rubric requires a sandbox hub; these lines keep that requirement for a non-lym campaign's fixer, reviewer and judge.
Fix: reword each to the charter's `## Substrate` section ("an instance of the substrate", "the billed tier", "a second instance"), and keep the `tools/sandbox` suite sentence only as "when the repository keeps a suite file for the module".

(Out of lens, one line: `docs/overview.md:1980` still describes the hardener as running "against throwaway sandbox hubs" — a doc the change made stale; belongs to code-affected-set.)

No throwaway repository created. Tool calls: none — the context held everything this lens needed.
