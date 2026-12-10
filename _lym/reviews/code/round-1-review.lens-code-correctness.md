```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens review of the committed diff, for round 1.

**List: each function or branch, the case I ran, and whether it is correct**

- `internal/runprofile/template.yaml`, the solid and wide `darn` and `sampler` blocks. Case: `profiles.Settings("solid"|"wide", "darn"|"sampler")` with the `loom.code` area. Both blocks give max 1 and hard 2, the same as light's. Correct.
- `TestTemplateLadder` rows `{"solid", 2, 2, 1, 1}` and `{"wide", 3, 2, 1, 1}`. Case: `perch(1)` gives `{max 1, hard 2}`. That matches the darn and sampler blocks at `template.yaml:73-76` and `:90-93`, and the tapestry and arras code blocks still give 1. Correct.
- `configcli_integration_test.go:441-446`, with `solidDarn = lightDarn` and the chained `strings.Replace`.
  - Case: the first `Replace(template, lightDarn, lightDarnSolo, 1)`. The first match is light's darn at `template.yaml:56-57`. Speed's darn is 0/1. Speed's tapestry and arras code lines sit under `tapestry:` or `arras:`, not `darn:`. The docs, research and driver darn blocks open with `darn: {writer…}`.
  - Case: the second `Replace(olderTemplate, solidDarn, solidDarnBase, 1)`. Light's block is now solo, so the first match is solid's darn at `:73-74`, ahead of wide's at `:90-91`. `profilesPlanted` hits the same block.
  - Case: the reconcile, with file 5/4, base 3/4 and template 1/2. The hard cap is at its base value (4), so the expected update is `4 -> 2`. The max differs from base (5 vs 3) and the template moved, so the expected differs is `file 5, template 1`. Light's `reviewer_fan` is in both file and base but not in the template, so it is removed.
  - Changing `solidDarnBase`'s max from 1 to 3 is needed. With base 1 equal to template 1, the template would not have moved that key and nothing would land under differs. Correct.
- `ensure_integration_test.go:461-469`: the same chain in one expression, and `hubProfiles` replaces the unique `solidDarnBase`. The expected `solidDarnFollowed` is 5/2 and the walk lines are `4 -> 2` and `file 5, template 1`. Correct.
- `riskbudget_integration_test.go` steps. Case: empty → layered 2/3, `notes.md` → speed 0/1, `core/c.go` → wide 1/2, pawl → layered 2/3. The moved-file case gives 1/2, and the `wire` and `perchHardCap` path expects budget 1, hard 2 and the `wide.darn…hard_max_bounces` route. All three budgets are still distinct, so each step still tells high, low and layered apart. Correct.
- `config_test.go:417-419`, with `procedureLenses["code-tests"] = true`. Case: `procedureLenses` feeds only `emphasisLineGaps` (`:482`) and the leanness check (`:471`). `writerFanGaps` takes `wantOrders`, not `procedureLenses`, so the writer-runs-every-procedure check is not loosened. The exemption lets the `code-tests` lens, which ends in "Your list:" and has no emphasis line, pass now that no seeded fan names it. The lens count of 39 and the `code-tests` sentence assertions still hold. Correct.
- The fan counts and order in `config_test.go:374` and `:392`: `review-code` is 3 lenses, `code-correctness, code-affected-set, code-scope`, matching `template.yaml:443-446`. Correct.
- `csharp.yaml:51-55`: the layer fan still starts with the base fan's entries in order, then `numerics`. Correct.

**Findings**

None.

Outside my lens, briefly: after a reconcile, a hub that tuned solid's darn to max 5 gets hard cap 2, below its budget, which the `loom.code.hard_max_bounces` contract says it must not be. The reconcile tests already produced this shape before the diff (`4 -> 3` with max 5), so the diff did not introduce it.

Tool calls: none, since the inherited context held everything the procedure needed. No throwaway repositories were created.
