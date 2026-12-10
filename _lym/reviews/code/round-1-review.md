---
verdict: APPROVED
---

No finding survives consolidation.
All four lens forks returned no findings, and the handler's holistic review found none.

## Holistic review

- **Against the goal.**
  `code-tests` leaves `review-code` in the base template and in the C# layer, the only shipped layer that overrides that fan.
  The solid and wide darn and sampler blocks drop to 1 round with hard cap 2.
  Tapestry, arras, docs, research and driver were already at 1 round, and speed's darn and sampler blocks run 0.
  The `loom.code.max_bounces` default is 1.
  No hunk touches a reviewer or fixer model.
- **Focus 1, completeness.**
  `docs/dotnet-hub.md` drops the lens from its example fan.
  `docs/overview.md` names the fan but not its members.
  No stencil or spec names `code-tests`.
  `internal/configsync/testdata/profiles-flat.yaml` keeps the old rounds, as an old-format migration fixture should.
- **Focus 2, the kept lens and its exemption.**
  The decision asks only that the lens leave the Code perch, so keeping it defined is within scope.
  The summary grounds the choice: a hub `review-code` override that still names the lens keeps loading.
  `procedureLenses` feeds only `emphasisLineGaps` and the leanness check.
  `writerFanGaps` reads `wantOrders`, so the exemption does not loosen the check that a writer runs every procedure.
- **Focus 3, the reconcile fixtures.**
  The first replace turns light's darn block solo.
  The second therefore lands on solid's block ahead of wide's, and speed's 0/1 block never matches.
  `solidDarnBase`'s max moved to 3 in `configcli`, matching `hubreconcile`.
  Without that move, base and template would agree and nothing would land under differs.
  Both tests still prove the update path (`4 -> 2`) and the kept-value path (`file 5, template 1`).
- **Focus 4, the risk budgets.**
  The high-risk (1/2), low-risk (0/1) and layered (2/3) budgets stay distinct.
  Each step therefore still tells which source supplied the budget.
- **Focus 5, docs and comments.**
  The cited commits `492ad0530` and `324ef1cda` match the range's log.
  `acted-on` is an allowed status, and the outcome opens with no status word.
  The template's "every profile" line holds for every profile it ships.
  The study supports the summary's claim about a second round: one high-impact darn defect, raised in round 1 and deferred.
- **Merge danger.**
  `two-way` holds.
  The diff changes template values, which the reconcile carries only into hub files that still hold the earlier value.
  It changes no setting's meaning and no record format.
  The blast radius, `review`, covers what the diff can break.

## Rejected

- A hub that tuned solid's darn max to 5 ends with hard cap 2 after the reconcile, below its budget. This predates the diff: the base fixtures already produced `4 -> 3` with max 5, and the reconcile rule is unchanged.
- `internal/lenses/config_test.go:722` still lists `code-tests` in a `remove:` fixture. This is harmless, since the lens stays defined and the subtest still empties `review-code`.
- No test pins the C# layer's exact `review-code` list. A regression would only add a review lens, so it is not critical under the test-economy rule.
