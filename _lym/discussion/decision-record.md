## Goal

```markdown
## Seen

On 2026-12-26 a dev build made for a trial in one sandbox hub was started in another hub by accident.
It took that hub for its own: it seeded stencils and specs, reconciled the hub-wide config, wrote reinterpretation markers and committed it all.
The installed lym refuses one of the values it wrote, so `lym beam status` failed there until the value was set back by hand.
The same build also seeded stencils and specs in the hub it was built in.

## Cause

`internal/hubreconcile` and the stencil and spec seeding treat a dev build as any other new build.
Nothing asks whether the hub was meant to run on it.

## Decided

The operator decided on 2026-12-26 that a dev build never rewrites the settings of a hub it was not meant for.

- A dev build, as `buildinfo.IsDev` tells, writes no tracked hub-wide file of a hub that is not its sandbox:
  no config reconcile, no marker, no build stamp, no stencil, no spec and no rendered page.
- A hub is its sandbox when the hub the dev build's checkout belongs to lists it in `creel.sandbox_hubs`.
  Reuse the reading in `internal/sandboxhub`. The hub the build was made in is not its own sandbox.
  A list that does not read counts as not listed.
- In any other hub a dev build refuses, before it writes or starts anything, the verbs that bring a hub or beam up:
  `lym beam start`, `lym beam start-goal`, `lym machine start` and `lym adopt`.
  The message names the installed lym and, as the way forward for a trial, `creel.sandbox_hubs`.
  `lym machine start` without a shortname refuses before it touches the first hub.
- Every other verb goes on there with the config as it stands, and says in one warning that it reconciled nothing.
- In a sandbox hub nothing changes.
- The installed build, and a binary with no build channel such as a test binary, behave as today.

The decision stands in one place that the reconcile, the seeding and the start verbs all ask.

`dev-build-leaves-launchers` takes the desktop launchers; leave them out here.

## Tests

Extend the existing tests of these packages rather than adding new files.
Cover a listed hub, an unlisted hub, the hub the build was made in and a list that does not read;
check for the unlisted hub that no file and no commit is made.
Keep the packages' `doc.go` files, the help texts and the docs on dev builds true.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-26): The hardener's own throwaway hubs are a dev build's sandboxes

Decision: A hub under the checkout's own harden sandbox root counts as that checkout's sandbox, beside the hubs creel.sandbox_hubs lists. No other unlisted hub does.

Rationale: lym harden sandbox new makes those hubs to run on the worktree's own .dev-bin lym, and they stand in no list, so the listed-hubs rule alone would stop the hardener.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - clone-first-config-write-by-dev-build (class decision, severity MEDIUM, open in rounds 1)
  - clone-new-hub-lacks-worktree-defaults (class design, severity MEDIUM, open in rounds 1)
  - config-preset-and-reconcile-ungated (class design, severity MEDIUM, open in rounds 1)
  - heddle-pages-rendered-by-dev-build (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-f6481e -->
- Ruled by arbiter on 2026-12-26, on finding F1, at round 1 at Code-Bouncer of run dev-build-spares-other-hubs: Choice A, keep the code: a dev build's \`lym fabric clone\` writes the first config, markers and repo defaults of a new hub whose board holds no config, since that hub has no settings to rewrite; in a hub whose board holds config it still writes none.
<!-- /lym:ruling arbiter-r1-f6481e -->
