# Hardener: a campaign names its own substrate, not a lym sandbox hub

The hardener recipe is meant to harden any repository's code.
Its seed and rubric stencils assumed the code under review is lym:
every finding was to be driven on a hub built with `lym harden sandbox new`, and the charter writer read the modules' `lym` verbs.
A repository with no lym verbs and its own harness, such as one driven by `tenter run --grants <f> -- prog`, could not run a campaign.

## What changes

- **`hardener.substrate`** names how a round drives a finding:
  - `lym-hub`, the template's value: throwaway lym hubs under the run's sandbox root, the substrate of lym's own modules;
  - `live-tier`: the repository's own live tests, in the tiers the live gate runs;
  - `harness`: the command **`hardener.harness`** names.

  Both keys are open to a task's `run_settings`.
  A value outside the three is refused by the config's value check, naming the key.
- **The seed's brief** (`Campaign.SeedBrief`) now renders a substrate paragraph after the module paragraph (`internal/hardenshed/substrate.go`).
  It states the substrate's setups, its deploy step after a source change, its rules and what the teardown check covers.
  Only the `lym-hub` paragraph names `lym harden sandbox new`, `--single-repo`, the `.dev-bin` lym, the `lym fabric` sandbox rule and `lym harden sandbox list`.
- **The seed stencil** (`harden-template-seed.md`) names no lym verb.
  The charter writer reads each module's public surface, whatever it is.
  The charter's `## Layouts` section becomes `## Substrate`, which carries the brief's setups, deploy step and rules forward.
- **The rubric** (`harden-rubric-review.md`) names no lym verb either.
  "Deploy first", "Drive the real substrate", "Drive every charted setup" and "Keep the substrate clean" point at the charter's `## Substrate` section.
  The `lym selfreport create` ban becomes "File no issue".
  The job-kill and coverage examples no longer assume git pushes or lym's own lease and takeover machinery.
- **The recipe's** review and fix instructions name the substrate and its deploy step in place of the sandbox build.
  A regression test goes in a tier the live gate runs, not "tier 2", and the overview and `PATTERN.md` updates apply where the repository has them.
- **`CheckCampaign`** refuses a `harness` substrate whose `hardener.harness` is empty, first, routed to the key's layer.
  It checks that each package holds a test of the live gate's tiers on `lym-hub` alone,
  since that check reads lym's own `tiergate.Require` markers, which another repository's tests lack.
  Its other refusals and `lym harden sandbox` are unchanged.

## Design decisions

- The template keeps `lym-hub`, so every existing campaign behaves as before with no config write.
  A hub whose repository is not lym sets `hardener.substrate` and `hardener.harness` in the task's `run_settings` or its hub file.
  Detecting "is this repository lym" in code was rejected: it would hard-code one repository's shape.
- The stencils hold no conditionals, so the substrate-specific text lives in Go and reaches the stencils through the existing `seed_brief` marker.
  The rubric is a marker value with no markers of its own, so it defers to the charter's `## Substrate` section, which the seed writes from that brief.
- The live gate is unchanged: it still runs the `harden-live` key over the configured packages, and each round's reaps still run.
  On a substrate other than `lym-hub` the sandbox root stays empty, so a reap finds nothing.

## Tests

- `TestCampaignSeedBrief` pins each substrate's paragraph.
  `lym-hub` names the sandbox verbs and the `.dev-bin` lym; `harness` names its command; neither `harness` nor `live-tier` names a `` `lym `` command.
- `TestHardenRoundKey/BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym` runs the hardener Bouncer's seed with the shipped seed and rubric stencils.
  It runs over a worktree holding a Rust crate on a `harness` substrate,
  and asserts the seed prompt holds the rubric, the package and the harness command, and no `lym harden`, `.dev-bin`, `sandbox hub`, `lym fabric` or `lym selfreport`.
- `TestCheckCampaign` gains the empty-harness refusal and the skipped tier-test check on `harness` and `live-tier`.
- `TestLoadConfig` loads both new keys and refuses an unknown substrate.
  `TestModules_EveryTemplateKeyClassified` lists the two keys.

## Merge danger

**Door:** two-way
**Blast radius:** hardener
