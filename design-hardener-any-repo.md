# Hardener for any repository: a campaign names its own substrate, not a lym sandbox hub

`hardener-any-repo` · Task · enhancement, stencil, shed · running · Code-Burler-Review

## What was seen (2026-12-08)

The operator meant the hardener recipe to harden any repository's code.
On the tenter hub, ten:orch read the hardener's stencils and judged the recipe unfit for tenter, so it ran no hardener run:

- `_lym/stencils/harden/harden-rubric-review.md` requires every finding to be driven on a sandbox hub built with `lym harden sandbox new`,
  and drives the modules' own lym verbs against it.
- `harden-template-seed.md` has the charter writer read the modules' lym verbs and their `--help`.

No lym verb refused anything; the recipe assumes the code under review is lym.
tenter has no lym verbs and no hub to drive; its own harness is `tenter run --grants <f> -- prog`.
tenter's breakout work went to darn tasks with profile `driver` instead.

## Idea

- The hardener's substrate is the repository's own: the campaign names how a finding is driven,
  such as a harness command or the repository's live test tier, and a lym sandbox hub is one such substrate, the one for lym itself.
- The seed and rubric stencils name no lym verb unless the campaign's substrate is a lym hub:
  the charter writer reads the modules' public surface, whatever it is.
- The campaign check (`internal/hardenshed/campaign.go`) and `lym harden sandbox` stay as they are for a lym substrate.
- A test runs a hardener campaign's seed against a repository that is not lym.
