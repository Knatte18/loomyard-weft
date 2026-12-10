# Narrow the Code-Review perch: drop the code-tests lens, run one round

Acts on `docs/research/arras-code-perch-yield.md`, for every recipe with a Code-Review perch.

## What changes

- **The `code-tests` lens leaves the `review-code` fan**, in the base template and in the C# language layer.
  In the study it raised 209 findings over 75 landed runs and no defect:
  every one asked for a test, a stronger assertion or another test shape,
  while the repository wants fewer, broader tests.
  The Code-Review round now fans out over `code-correctness`, `code-affected-set` and `code-scope`, plus `numerics` under the C# layer.
- **The Code-Review perch runs at most one round in every starting profile.**
  The tapestry and arras blocks already gave it one round;
  the `solid` and `wide` profiles gave darn and sampler runs two and three.
  Those blocks now set `loom.code.max_bounces: 1` and `hard_max_bounces: 2`, as `light` does.
  `speed`'s zero-round darn and sampler blocks are unchanged.
- The reviewer models are unchanged.
- The study's preamble and index entry record it as acted on.

## Design decisions

- **The `code-tests` lens prose stays in the lens library.**
  A hub `lenses.yaml` that overrides `review-code` repeats the template's list, as `docs/dotnet-hub.md` shows;
  deleting the lens would make such a fan name an undefined lens and fail the hub's config load.
  Kept as a dormant lens, it costs nothing and loads.
  The example in `docs/dotnet-hub.md` drops it, so a hub copying it follows the new fan.
- **The hard cap stays one above the single round.**
  With `auto_accept` on, a one-round budget accepts round 1 unless it holds an open BLOCKING finding,
  which escalates to the run's parent.
  A cap of 2 keeps the parent's choice to grant one more round there,
  the one case where a second round found a high-impact defect in the study;
  no round past the first runs without that grant.
  It also keeps the profiles' documented rule that each perch's hard cap is its rounds plus one.
- Hubs pick up both changes through the template reconcile:
  the lens fan where the hub file does not override `review-code`,
  and the profile values where the hub's `profiles.yaml` still holds the earlier template value.
  A hub that tuned either keeps its own value.

## Tests

- `TestTemplateLadder` pins one Code round for darn and sampler in every profile.
- The review-code fan order test pins the three-lens fan.
- The reconcile tests that plant an older `solid` darn block now find it by light's text,
  since the two blocks read alike, and expect the hard cap update `4 -> 2` and template value `1`.
- The risk-budget tests take `wide`'s darn block at budget 1 and hard cap 2.

## Merge danger

**Door:** two-way
**Blast radius:** review
