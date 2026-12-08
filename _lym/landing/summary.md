# hardener: let a campaign name its own substrate, not only lym hubs

The hardener recipe could only harden lym itself.
Its rubric and seed stencils required every finding to be driven on a sandbox hub built with `lym harden sandbox new`,
and had the charter writer read the modules' `lym` verbs and their `--help`.
A repository with no lym verbs and no hub to drive, such as one whose own harness is `tenter run --grants <f> -- prog`, had no way to run a campaign.

This change makes the substrate a config choice, so a campaign can harden any repository's code.

## What changes

- New key `hardener.substrate`, one of:
  - `lym-hub` (the template's value): throwaway lym hubs under the run's sandbox root, as before;
  - `live-tier`: the repository's own live tests;
  - `harness`: the command named by the new key `hardener.harness`.
- `internal/hardenshed/substrate.go` holds the substrate constants and renders one brief per substrate.
  `Campaign.SeedBrief` now returns the module paragraph, a blank line, then that substrate brief.
  Only the `lym-hub` brief names `lym harden sandbox new`, `.dev-bin`, `lym fabric`, `lym harden sandbox list` and the `tools/sandbox/` suite files.
- The seed stencil (`harden-template-seed.md`) replaces the charter's `## Layouts` section with `## Substrate`:
  the setups a round makes, the deploy step after a source change, and the rules the substrate sets.
  The charter writer reads the modules' public surface, whatever it is, instead of their `lym` verbs.
- The rubric stencil (`harden-rubric-review.md`) and the fix-row instructions in `hardener-recipe.yaml` now defer to the charter's `## Substrate` section for deploying, driving, making instances and teardown.
  They name no lym verb.
  Sandbox-hub wording becomes the charter's substrate, or "a second instance of the substrate" where a rule needs one beside the first.
  Tier numbers become "in a tier the live gate runs" and "the billed tier".
- `CheckCampaign` refuses a `harness` substrate whose `hardener.harness` is empty or blank, first in its order.
  The refusal routes through the layer that set `hardener.substrate`.
  The check that each package holds a tier-marked test now runs on `lym-hub` alone, since it reads lym's own tier markers.
- `LoadConfig` and `CheckValues` refuse a `hardener.substrate` that names none of the three values.
  `LoadConfig` also checks the resolved value, so `substrate: null` in an upper layer, which overrides the template's value but passes the per-document check, is refused too.
- `internal/hardenshed/doc.go`, `docs/overview.md`, `internal/shedrun/seed.go` and the template comments describe the substrate instead of assuming sandbox hubs.
- `configreg_test.go` lists the two new keys, and the test fixtures in `envkit` and `shedrecipe` set `Substrate: lym-hub` explicitly.

## Design decisions

- `lym-hub` is the template's default, so existing lym campaigns behave as before without a config write;
  a repository that is not lym sets the substrate in its run settings.
- `lym harden sandbox` and the sandbox root stay as they are; on another substrate the sandbox root stays empty and each reap finds nothing.
- `substrateBrief` panics on an unknown substrate rather than returning an error, since `LoadConfig` has already refused one.
- The shared stencils name no substrate command at all; the seed brief is the one place those commands come from.

## Tests

- `TestCampaignSeedBrief` covers each substrate:
  the `lym-hub` brief holds the sandbox verbs, the `harness` brief names its command, and the `live-tier` brief holds no `` `lym `` verb and no `.dev-bin`.
- `TestCheckCampaign` covers the blank-harness refusal and the skipped tier-test check on `live-tier`.
- `TestLoadConfig` covers a harness config, an unknown substrate and a null substrate.
- `BouncerRowSeedsTheShippedCharterPassOverARepositoryThatIsNotLym` runs the shipped seed and rubric stencils over a Rust worktree with a `harness` substrate.
  It checks that the seed prompt names the package and the harness command, and holds none of `lym harden`, `.dev-bin` or `lym fabric`.

## To check by hand

- No hardener campaign has been run end to end on a repository that is not lym.
  The seed test stops at the seed prompt; whether a charter written from it gives rounds a workable `## Substrate` section on such a repository is unproven.
- On `live-tier` and `harness`, no check confirms that a package holds a live test,
  so a campaign whose packages have none starts without a refusal.

## Merge danger

**Door:** two-way
**Blast radius:** hardener
