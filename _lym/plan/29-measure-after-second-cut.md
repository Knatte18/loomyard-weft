# Card 29 — measure-after-second-cut

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**After:**
- `1-measure-before`
- `28-gitrepo-second-cut`

**Intent:**
Measure the after figures again, by card 1's rules, once the second cut cards have landed.

1. For each of `internal/landingshed`, `internal/fabriccore`, `internal/fabricengine`, `internal/fabriccli`, `internal/pairteardown` and `internal/gitrepo`, one at a time,
   run `lym gate test --no-carry --tier 1 ./internal/<package>` and, right after it, take `latest.git_calls` of the package's tier 1 row in `lym gate report --slug test-cut-landing-fabric`'s `package_costs`,
   with the call's test count and start time.
2. Count each package's test lines and top-level tests other than `TestMain` as card 1 did, and the same for `internal/landingcore`.
   `internal/landingcore` and `internal/fabriccore` state tier1 git calls as none.
3. Rewrite the `## After` rows of `docs/benchmarks/test-cut-landing-fabric.md`, and its text with this run's date and host.
   A package the gate finds past its cost baseline is raised with `lym gate baseline raise github.com/Knatte18/loomyard/internal/<package> --reason <why>` and named with its reason in `## Baseline rises` (D8).
4. State in `## After` the total test lines of the touched packages, `internal/landingcore` included, against the Before total of 59900.
   The total is below 59900.
   When it is not, do not report the cut as made: stop and report the shortfall to the run's parent, with the reasons each cut card recorded.

This card changes no code and adds no test.

**ImpactSummary:** One record file's after figures are rewritten; no code or test changes.

**Commit:** 29: Record the after figures of the second cut
