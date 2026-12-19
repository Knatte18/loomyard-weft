# Card 20 — creelcli-cut

**Custom:**
- `internal/creelcli#`
- `.scratch/test-cut-figures.md`

**After:**
- `1-boardengine-hold-judgement`
- `18-creelengine-cut`
- `19-creelcli-shared-hub`

**Intent:** The one deletion card of `internal/creelcli`, as the parent's added decisions order; `internal/creelcli` has no rule move, so its cut is this fold and D6's deletions (D3).
The type is `Custom` because the members it deletes are named by the redundancy report at run time.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/creelcli -out .scratch/test-redundancy-test-cut-board-creel-slack.md`.
   The package holds tier2 tests, the smoke tests of `smoke_tmux_test.go` and `smoke_broker_test.go`, so the parent's decision adds tier2 to the tags, and the report then covers `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` too.
   The stderr line `redundancy: ./internal/creelcli (<n> tests)` and the report's candidate list are the evidence.
2. Delete every test and `TestCreelCLI` subtest the report lists as removable whose rule a kept flow or a kept `internal/creelengine` row or flow holds; a subtest that re-checks a creel engine rule goes (D6).
   `TestCreelCLI` keeps its CLI-owned flows (D5): `hubs`, cross-hub post and read, `post --parent`, tented `--parent`, and the post, wait and read cycle.
   The hub-directory tests are already tier0 and only fold.
3. `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` keeps every behaviour `pattern/PATTERN-strand-broker.md` and `pattern/PATTERN-tent-git-writes.md` say it holds, refusals included, and the step functions `checkGatedKindsRunOnTheHost` and `checkGitReachesTheHostThroughTheShim` those files name; only calls that repeat a held behaviour go (D5, D9).
4. A test that broke before, or guards lost mail or corrupt records or run state, keeps a row (D6).
5. Delete the helpers nothing uses afterwards; every helper of `smoke_helpers_test.go` stays.
6. Run the report again with the same command and confirm no kept test lost its only holder.
   When it shows a rule with no holder left, restore the deleted test or subtest, or add the rule as a step of a kept flow, before this card's commit, and run the report again.

Record under `## Rule map` in `.scratch/test-cut-figures.md` each deleted top-level test and `TestCreelCLI` subtest under the family whose row or flow holds its rule, and write those rule-map lines into this card's commit message body.
No production code changes.

**ImpactSummary:** Test-only over `internal/creelcli`: report-listed subtests and tests go, the CLI-owned flows and the broker smoke test's held behaviours stay; production code stays as it is.
