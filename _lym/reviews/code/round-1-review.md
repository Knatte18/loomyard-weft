---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: contracts/recipes/hardener-recipe.yaml:152
    summary: The recipe's fix row and the rubric still give every substrate's seats lym-hub-only instructions that a harness or live-tier campaign cannot carry out, so the Idea bullets that the substrate is the repository's own and that the stencils name lym only for a lym hub are built only in part.
    fix: "Reword each leftover in terms of the charter's `## Substrate` section. Recipe Harden-Burler-Fix instructions: replace 'Drive the neighbours of each fix on a sandbox hub as well as' with 'Drive the neighbours of each fix on the charter's substrate as well as'. Replace the `tools/sandbox/SANDBOX-<MODULE>-SUITE.md` sentence with one that holds for any repository, such as 'When the repository keeps a suite file for the module, extend it with the behaviour the review surfaced and keep its coverage check green in the same change'. Or move the lym-specific form of that sentence into `lymHubBrief` in internal/hardenshed/substrate.go. Recipe Harden-Burler-Review comment above `tool-use: true`: replace 'the sandbox hubs' state' with 'the substrate's state'. contracts/stencils/harden/harden-rubric-review.md: in 'Re-drive earlier fixes', replace 'against the sandbox' with 'on the charter's substrate'. In 'Run a real LLM test alone', replace 'one named tier-3 test' with 'one named test of the billed tier'. In the judge's 'Grade on evidence', replace 'no second-hub run' with 'no run on a second instance of the substrate'. In the improvised-scenarios list, replace 'scope across hubs and worktrees' with 'scope across instances and worktrees'."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/shedrecipe/entries_harden_test.go#TestHardenRoundKey
    summary: The subtest BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym asserts the static prose of the seed and rubric stencils, which PATTERN-test-speed forbids.
    fix: "In the subtest BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym, remove \"# Hardener rubric\" and \"`## Substrate`\" from the presence list, and remove \"sandbox hub\" and \"lym selfreport\" from the absence list. Keep the assertions on values Go fills: \"`src`\", \"the command `\" + harness + \"`\", and the absence of \"lym harden\", \".dev-bin\" and \"lym fabric\", whose only source is SeedBrief's lym-hub brief. That remains the run of a seed against a repository that is not lym, which the answer key asks for. Unverified: that the trimmed subtest still fails when SeedBrief renders the lym-hub brief for a harness config."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hardenshed/config.go#LoadConfig
    summary: "A null hardener.substrate in any layer (`substrate: null`, or the key with no value) replaces the template's lym-hub in the merge but decodes to a nil pointer, so checkValues skips it. LoadConfig returns Substrate \"\", CheckCampaign passes it, and substrateBrief then panics the loom process at the seed render. The panic message claims LoadConfig refuses that value; it does not."
    fix: "In LoadConfig, after the yaml.Unmarshal into cfg and the checkValues call, refuse a cfg.Substrate that slices.Contains(substrates, ...) rejects. Use the same refusal text checkValues builds for the key \"substrate\", and the same reviewbudget.Route way forward and `lym loom resume` tail that the checkValues refusal path uses. Then the empty value reaches neither CheckCampaign nor substrateBrief. Add a row to TestLoadConfig with contents \"substrate: null\\n\" that wants the \"hardener.substrate\" refusal. Unverified, read only by the code-correctness fork: the claim that internal/yamlengine.Merge lets an upper null replace the template value."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1980
    summary: The overview's hardener entry still says the recipe runs a live-substrate module against throwaway sandbox hubs, built by lym harden sandbox new. The diff changed the matching sentence in the package doc, the recipe header and shedrun's RecipeHardener comment, but not this one.
    fix: "In docs/overview.md's hardener entry, reword 'It *runs* a live-substrate module against throwaway sandbox hubs round after round,' to 'It *runs* a live-substrate module on the substrate `hardener.substrate` names, throwaway lym sandbox hubs by default, round after round,'. Qualify the line '`lym harden sandbox new` builds the sandbox hubs, ...' as the `lym-hub` substrate's, for example 'On the `lym-hub` substrate, `lym harden sandbox new` builds the sandbox hubs, ...'."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hardenshed/campaign.go:59
    summary: The empty-harness refusal routes by the layer that holds `harness`. When the operator set `substrate harness` in the task's run_settings and no layer holds `harness`, the way forward is the hub-wide `lym config hardener --set harness=<n>` write from the prime, which would set one task's command for every hardener task of the hub.
    fix: "In CheckCampaign's harness refusal, call in.refuseKey(\"substrate\", ...) in place of in.refuseKey(\"harness\", ...), so the way forward routes to the layer that set the harness substrate, which is the task's run_settings in the case above, keeping the same message text. Unverified: that reviewbudget.Route's default branch for a key no layer holds prints the hub-wide `--set <key>=<n>` write, as the code-correctness fork read at internal/reviewbudget/reviewbudget.go:113-123."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/testkit/envkit/envkit.go:829
    summary: The shared hardenCampaign fixture builds a hardenshed.Config with no Substrate, which substrateBrief now panics on. The diff gave every other hardener fixture SubstrateLymHub.
    fix: "In envkit.go's hardenCampaign, add `Substrate: hardenshed.SubstrateLymHub,` to the Config literal beside Packages."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hardenshed/campaign_test.go:52
    summary: TestCheckCampaign's rows HarnessSubstrateSkipsTheTierTestCheck and LiveTierSubstrateSkipsTheTierTestCheck pin the same branch, `cfg.Substrate != SubstrateLymHub` at campaign.go:73; neither can fail without the other.
    fix: "Delete the HarnessSubstrateSkipsTheTierTestCheck row from TestCheckCampaign. LiveTierSubstrateSkipsTheTierTestCheck covers the same branch and needs no harness command."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hardenshed/campaign_rows_test.go#TestCampaignSeedBrief
    summary: The row AHarnessSubstrateNamesItsCommandAndNoLymVerb repeats what TestHardenRoundKey/BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym asserts on the same SeedBrief output, namely the harness command and the absence of lym verbs and .dev-bin.
    fix: "In TestCampaignSeedBrief's AHarnessSubstrateNamesItsCommandAndNoLymVerb row, remove the wantAbsent list and keep wantSubs, which pins the brief's `harness` name and command at the package's own surface. Keep the lym-hub and live-tier rows, which no other test covers."
---

### [BLOCKING] Leftover lym-hub instructions in the fix row and the rubric
**Location:** contracts/recipes/hardener-recipe.yaml:152, with contracts/stencils/harden/harden-rubric-review.md
**Issue:** The focus asks whether each leftover phrase leaves a non-lym campaign's seat with an instruction it cannot carry out.
It does, for each of them:
- The fix row orders "Drive the neighbours of each fix on a sandbox hub".
  It also orders extending `tools/sandbox/SANDBOX-<MODULE>-SUITE.md` and keeping "the sandbox coverage test" green.
- The rubric orders "Re-drive each prior round's fixes against the sandbox" and "one named tier-3 test".
  It also orders "scope across hubs and worktrees", and the judge's rule grades a concurrency claim on "no second-hub run".

A tenter campaign has no sandbox, no hub and no lym tier numbering.
Its fixer, reviewer and judge are told to do things the substrate does not offer, which is the defect the board entry reports.
The diff's own lines just above already use substrate-neutral wording: the deploy step and "a second instance of the substrate".
The fix finishes that sweep.
The YAML comment at the review row is not prompt text but states the same lym-only premise, so it is listed with the rest.
Two forks found this; it is one enumeration gap, filed once.

### [BLOCKING] The non-lym seed test pins static stencil prose
**Location:** internal/shedrecipe/entries_harden_test.go, subtest BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym
**Issue:** PATTERN-test-speed (pattern/PATTERN-test-speed.md, "No test pins a stencil's static prose") is a listed constraint, so a violation of it is BLOCKING.
The subtest wants "# Hardener rubric" and "`## Substrate`" present and "sandbox hub" and "lym selfreport" absent.
All four come from the seed and rubric stencils' fixed text, not from anything Go fills.
The answer key's licensed test is the seed run over a repository that is not lym, and its Go-filled assertions remain once these are dropped.
The absence list does not hold a rule across the stencil family either.
It samples a few strings and passes while the rubric still says "against the sandbox" (F1).

### [MEDIUM] A null substrate passes every check and panics at the seed
**Location:** internal/hardenshed/config.go#LoadConfig
**Issue:** The focus asks whether a real run can reach substrateBrief's panic.
A missing key gets the template's lym-hub, and `substrate: ""` is refused, so neither reaches it.
A null value is the gap:
- `valueDocument.Substrate` is a `*string`, and a YAML null decodes to nil, so checkValues passes it.
- `Config.Substrate` then decodes to "".
- CheckCampaign skips both the harness check and the tier-test check for "".
- Preflight passes, and `Bouncer` calls SeedBrief, which panics the loom process.

The finding is PLAUSIBLE: it rests on the fork's reading that a null in an upper layer replaces the template value in the merge.
That reading is not confirmed by a run.

### [MEDIUM] docs/overview.md still describes a lym-only hardener
**Location:** docs/overview.md:1980
**Issue:** The repository's module overview keeps "against throwaway sandbox hubs" and the sandbox build line as the hardener's whole description.
The diff changed every other place that says so.
The recipe's own fix-row rule asks for the overview to move with the module's invariants.

### [LOW] The empty-harness refusal can route to a hub-wide write
**Location:** internal/hardenshed/campaign.go:59
**Issue:** Routing by `harness` sends an operator who set only `substrate: harness` in a task's run_settings to a hub-wide `harness` write from the prime.
Routing by `substrate` sends them back to the layer where they chose the harness substrate.

### [LOW] The envkit hardener fixture lacks a substrate
**Location:** internal/testkit/envkit/envkit.go:829
**Issue:** The full-env tests that use the fixture build engines only, so none panics today.
The fixture is the one hardener Config literal the diff left without a substrate.

### [LOW] Two TestCheckCampaign rows pin one branch
**Location:** internal/hardenshed/campaign_test.go:52
**Issue:** The tier-test skip is a single `!= SubstrateLymHub` comparison.
One non-lym row catches its break.

### [LOW] TestCampaignSeedBrief's harness row repeats the seed subtest's assertions
**Location:** internal/hardenshed/campaign_rows_test.go#TestCampaignSeedBrief
**Issue:** The focus asks whether the harness and live-tier rows duplicate the shedrecipe test.
The harness row's absence checks duplicate the end-to-end subtest's assertions on the same brief.
The live-tier row and the lym-hub rows cover cases nothing else does.

## Rejected

- Backtick inside a harness command breaking the brief's code span: a cosmetic render quirk of operator input that the charter writer reads past; the code-correctness fork did not raise it either.
- Focus on the live gate on live-tier and harness substrates: a run that starts no test binary over named packages is marked red with a deferred line (internal/hardenshed/live.go NewLiveGate), so it fails honestly and never passes on nothing.
  The copies call runs the same key and is recorded without changing the mark.
  The tmuxkit stray-cover list is lym-specific, but it is reported only and predates this diff.
- Focus on merge danger: an older binary warns on a base-layer key its template lacks and keeps it, and its CheckValues ignores unknown keys.
  Reverting therefore leaves inert keys and refuses no run, so `two-way` holds.
  The diff's reach is the hardener's config, stencils and campaign check, which `hardener` names.
- Focus on repository docs for the new keys: no doc, PATTERN entry or config reference lists hardener.* keys, so the new keys need no doc entry.
  The stale overview prose is F4.
