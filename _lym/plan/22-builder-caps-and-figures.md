# Card 22 — builder-caps-and-figures

**Create:**
- `internal/websterengine/builderbudget_test.go`
- `internal/webstercli/builderbudget_test.go`
- `plan:internal/websterengine_test#builderCallCap` -> `const builderCallCap = 0`
- `plan:internal/websterengine_test#TestWebsterengineTests_StayWithinTheBuilderCallCap` -> `func TestWebsterengineTests_StayWithinTheBuilderCallCap(t *testing.T)`
- `plan:internal/webstercli#builderCallCap` -> `const builderCallCap = 0`
- `plan:internal/webstercli#TestWebsterCLITests_StayWithinTheBuilderCallCap` -> `func TestWebsterCLITests_StayWithinTheBuilderCallCap(t *testing.T)`

**Uses:**
- `internal/webstercli/doc.go`
- `internal/testkit/scankit#RequireFixtureBuilderCap`
- `internal/loomcli/builderbudget_test.go`

**After:**
- `15-engine-cut`
- `21-cli-cut`

**Intent:**
Cap each package's fixture builder calls at the count the cut leaves (D8), then take the after figures (D3, D9, D11).

- `internal/websterengine/builderbudget_test.go` and `internal/webstercli/builderbudget_test.go` are tier0 tests modelled on `internal/loomcli/builderbudget_test.go`,
  each calling `scankit.RequireFixtureBuilderCap` over its package directory.
  Each `builderCallCap` is set to the call sites into `internal/hubforge` and `internal/gitkit` that its package's test files hold after cards 15 and 21, the count the scan reports;
  the `0` in each declaration head is a placeholder for that count.
  The advice names extending the family's broad flow or adding a `webstercore` row.
  The engine's test lives in `websterengine_test` beside the rig; the CLI's in `webstercli`.
  The two scans add under 0.5 seconds to one tier0 run.
- After this card's commit, the last change to the three packages:
  1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1,tier2 -pkg ./internal/websterengine,./internal/webstercli,./internal/webstercore -out .scratch/test-redundancy-test-cut-webster.md` (D11, the parent's per-task redundancy decision).
     The change description quotes its `redundancy: <pkg> (<n> tests)` line for each of the three packages and names the candidate list as the evidence; no card edits `docs/benchmarks/test-redundancy.md`.
  2. For each of `internal/websterengine` and `internal/webstercli`, run `lym gate test --no-carry --tier 0 <package>` and read the package's tier0 `git_calls` from `lym gate report --slug test-cut-webster`'s `package_costs` right after it:
     it is 0, and its `latest.measured` equals, to the second, the `start` of that call's tier0 row in the report's `tier_runs`, found by its `call_id` and named beside the figure (D3).
     When it is not 0, find the tier0 test that reaches git: a tier0 test file whose `Geometry` leaves `Git` nil and reads, or that calls a `gitkit` spawn;
     narrow the call with `lym gate test --no-carry --tier 0 <package> -- -run <test>` to confirm it, move that test to tier1 or into its family's flow,
     then run the whole-package call and read the figure again.
  3. For each of the two packages, run `lym gate test --no-carry --tier 1 <package>` and read the tier1 `git_calls` the same way, beside the call's count of tests run and its start time (D9).
     As for the before figure, `webstercli`'s farm run skips its Landlock test and runs it on this machine, so the figure is the farm host's record; the description says so beside it.
     Count each package's test lines and top-level tests other than `TestMain` with `wc -l` and `grep '^func Test'` over its `_test.go` files.
     For `internal/webstercore` give the after figures alone and its tier1 git calls as none, its tests being tier0.
  4. When a call reports a cost finding for a package, raise it with `lym gate baseline raise <package> --reason <why>` and name the rise and its reason in the change description (D9).

**Commit:** 22: Cap webster's fixture builder calls at the post-cut count
