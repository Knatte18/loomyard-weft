# Card 24 — measure-after

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `1-measure-before`
- `20-landingshed-cut`
- `21-pairteardown-cut`
- `22-fabriccli-cut`
- `23-gitrepo-cut`

**Intent:**
Record the after figures D8 sets, once every cut card has landed.

1. For each of `internal/landingshed`, `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo`, one at a time,
   run `lym gate test --no-carry --tier 1 ./internal/<package>` and, right after it, take `latest.git_calls` of the package's tier 1 row in `lym gate report --slug test-cut-landing-fabric`'s `package_costs`,
   with the call's test count and start time, by the same rules as card 1.
2. Count each package's test lines and top-level tests other than `TestMain` as card 1 did, and the same for `internal/landingcore`, whose figures are after figures alone with tier1 git calls stated as none, as `internal/fabriccore`'s are.
3. Fill `## After` of `docs/benchmarks/test-cut-landing-fabric.md` with one row per package beside its before row.
   A package the gate finds past its cost baseline is raised with `lym gate baseline raise github.com/Knatte18/loomyard/internal/<package> --reason <why>`, by its import path, and named with its reason in `## Baseline rises` (D8).

This card changes no code and adds no test.

**ImpactSummary:** One record file gains its after table; no code or test changes.

**Commit:** 24: Record the after figures of the seven packages
