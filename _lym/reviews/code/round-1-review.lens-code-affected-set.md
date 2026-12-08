```yaml
lens: code-affected-set
outcome: reported
```

**code-affected-set — per change, the set found**

1. **New keys `hardener.substrate` / `hardener.harness`** — readers: `internal/hardenshed/config.go` (Config, ConfigSpec, valueDocument, checkValues), `internal/configreg/configreg_test.go` key list (covered); `LoadConfig` callers in `internal/loomcli/hardenwiring.go` and `darnwiring.go` (get template default; covered); `withHardenBudget` fallback unmarshals the template (carries `lym-hub`; covered); docs: no doc lists hardener.* keys (grep of docs/, PATTERN.md, pattern/ — covered); PATTERN-config-key-names: messages via `keyName`, comments name `hardener.harness` in full (covered). Test-support fixture `internal/testkit/envkit/envkit.go:829` `hardenCampaign` builds Config with no Substrate — **not covered** (F3).
2. **`Campaign.SeedBrief` output (modules + substrate paragraph)** — readers: `internal/shedrecipe/entries_bouncer.go:383` → `internal/shedadapters/bouncer.go:2152` seed_brief marker; tests `TestCampaignSeedBrief`, `entries_harden_test.go:216`, `bouncer_seed_test.go:135` (brief told directly). Covered.
3. **Seed stencil heading `## Layouts` → `## Substrate`** — readers: rubric (updated), recipe review-row instructions (updated), judge carry-forward wording in rubric (updated). No test asserts `Layouts` (grep found none). Covered.
4. **Rubric de-lymming** — remaining rubric lines the diff left untouched still assume lym hub — **not covered** (F2).
5. **Recipe fix-row instructions** — deploy-step and tier wording updated; neighbour-drive, `tools/sandbox` suite, coverage-test lines and tool-use comment not — **not covered** (F1).
6. **`CheckCampaign` tier-test gating to lym-hub** — callers: `hardenPreflight` (internal/loomcli/hardenwiring.go); tests `TestCheckCampaign` rows; doc `internal/hardenshed/doc.go` updated. Covered.
7. **Package/recipe docs "against throwaway sandbox hubs"** — updated: `internal/hardenshed/doc.go`, `contracts/recipes/hardener-recipe.yaml` header, `internal/shedrun/seed.go`; **not updated**: `docs/overview.md:1980-1983` (F4).
8. **Commit message / departures** — single commit, no `Pattern-Departure:`/`Loosened-Check:`/`Root-Cause:` trailer needed; directive declares no PATTERN changes. Nothing to raise.

**Findings**

- **F1 — MEDIUM — design — `contracts/recipes/hardener-recipe.yaml:152-156`** (and :115)
  Summary: the fix row still tells every campaign's fixer to "Drive the neighbours of each fix on a sandbox hub", to extend `tools/sandbox/SANDBOX-<MODULE>-SUITE.md` and to "keep the sandbox coverage test green" — a harness or live-tier campaign's fixer has no sandbox hub to make, contradicting the Idea bullet that the substrate is the repository's own and the diff's own rewrite of the deploy line just above; the tool-use comment at :115 ("the sandbox hubs' state") is the same leftover.
  Evidence: hardener-recipe.yaml lines 115, 152-156 as read.
  Fix: reword the neighbour drive to "on the charter's substrate", and make the `tools/sandbox` sentence conditional on the `lym-hub` substrate (or move it into `lymHubBrief`).

- **F2 — MEDIUM — design — `contracts/stencils/harden/harden-rubric-review.md:79`** (also :143, :97, :64)
  Summary: the rubric the diff rewrote still names lym-hub substrate: "Re-drive each prior round's fixes against the sandbox" (79), "no second-hub run" in the judge's evidence rule (143), "one named tier-3 test" (lym tier numbering, 97), "scope across hubs and worktrees" (64); on a harness/live-tier campaign the re-drive rule points at a nonexistent substrate and the judge's evidence rule asks for a proof the diff's own rule at 83 now calls "a second instance of the substrate".
  Evidence: rubric lines 64, 79, 97, 143 as grepped.
  Fix: "against the charter's substrate", "no second-instance run", "one named billed-tier test", "scope across instances and worktrees".

- **F3 — LOW — consistency — `internal/testkit/envkit/envkit.go:829-833`**
  Summary: the shared `hardenCampaign` fixture builds a `hardenshed.Config` with no `Substrate`; `substrateBrief` now panics on `""`, so any FullEnv test that reaches the hardener seed would panic instead of rendering. No current test does (shedbuild users only build engines, build_engines_test.go:111-112), but the diff updated the other fixtures (campaign_test.go, entries_harden_test.go) to carry `SubstrateLymHub`.
  Fix: add `Substrate: hardenshed.SubstrateLymHub` to the envkit fixture.

- **F4 — LOW — consistency — `docs/overview.md:1980-1983`**
  Summary: the hardener entry still says the recipe "*runs* a live-substrate module against throwaway sandbox hubs" and names `lym harden sandbox new` as how the campaign's hubs are built; the diff changed the matching sentence in `internal/hardenshed/doc.go:2`, the recipe header and `internal/shedrun/seed.go`, but not the overview entry, which now states the lym-only behaviour this change removes.
  Fix: reword to "runs a module on the substrate `hardener.substrate` names, by default throwaway lym sandbox hubs", and qualify the sandbox line as the `lym-hub` substrate.

**Tool calls**
1. grep of harden/bouncer stencils, recipe, `_lym/stencils`, test files naming SeedBrief/Config{, envkit users and docs — manifest lacked a sweep of remaining sandbox/tier wording, fixtures and doc mentions.
2. grep of SeedBrief wiring, envkit hardener users, hardenwiring_test/bouncer_seed_test configs — to see whether an empty-substrate fixture reaches SeedBrief.
3. grep of shedbuild harden tests and read of entries_bouncer.go:375-390 — confirm FullEnv users never call the seed.

No throwaway repository created.
