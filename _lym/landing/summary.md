# gatecli: decide non-farm gate rules in gatecore, cut live-hub tests

`internal/gatecli`'s non-farm integration tests drove their decisions through live hubs, so the package missed its tier1 and tier2 time targets.
This change moves those decisions into a new package, `internal/gatecore`, and tests them as tier0 table rows.
The integration tests keep a few broad flows over shared hubs for what only a live hub shows.

## What changes

- `internal/gatecore` is new.
  It imports only the standard library and does no I/O.
  It decides a call's scope shares and diff bases, the tests a gate key holds or runs, whether a tier starts its tests or reuses a green pass,
  the shared build, and how a detached call's front and runner answer and exit.
  Its package doc, `docs/overview.md` and `pattern/PATTERN-leaf-packages.md` describe it.
- `internal/gatecli` reads the hub, runs git and `go list`, converts the result into the facts of a `gatecore` decision, and renders or acts on the answer.
  `scope.go`, `only.go`, `detachfront.go`, `detachrun.go`, `green.go`, `run.go`, `status.go` and `guardscan.go` shrink accordingly.
  `endStrayLine` reads a superseded run's process record and line file only when the request is a card-verify.
- `scopes_integration_test.go`, `test_integration_test.go` and `detachfront_integration_test.go` are rewritten as flows over shared hubs.
  Each live check a deleted scenario made stays a step of a kept flow.
  Tests of the decisions themselves are `gatecore` table rows.
- `TestFarmListenAuthenticatesTheFarm` drives the two corrupt-token listen refusals again:
  for `"11"` and a 64-character non-hex token, it writes the token to the token path and asserts the "holds no farm token" refusal.
- `docs/research` records the move in the test-time study's outcome.
  Its statement that the package's tier1 and tier2 times stay within the spread of a shared host and above their 20 s and 30 s targets
  is not measured: no post-change timings are recorded, so the change claims no speedup.
- The `internal/gatecli/tierrun.go` line-length ratchet in `cmd/lym/filelength_test.go` drops to the file's new length.

## Design decisions

- `gatecore` takes plain facts and returns a result; it never reads a hub.
  A decision's tests build their facts by hand, which is what makes them tier0.
- The shared detach rig keeps its tier0 uncarried, so every step's call starts a runner.
- The base step "a prebuilding tier whose targeted package's tests do not use the lym binary builds nothing" has no live step now.
  The row `PackagesWhoseTestsDoNotImportTheKit` over `invocationsUseLymBinary` in `internal/gatecli/tierrun_test.go` holds the same behaviour.

## To check by hand

- Dropped live checks: the rewrite deleted scenarios, and some of their live checks may have no covering test.
  The kept flows hold these as steps: the hub env module layering, the prebuilt export, the plan edited between front and runner,
  the dotnet build steps, the shared build's env layering, the broken env config refusal and the standalone prebuilt export.
  Compare each deleted scenario of the three integration files with the flows and `gatecore` rows to confirm none else is uncovered.
- Run `lym gate test --wait --no-carry --host local --tier <n> ./internal/gatecli -- -count=1 -v` twice per tier on this commit and the base.
  No timings were measured for this description.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
