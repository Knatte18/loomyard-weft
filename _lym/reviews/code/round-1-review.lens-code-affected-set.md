```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

## Affected set per change

- **`farmwire.RunRequest.BuildKey`, `RunResult.BuildReused`, `ProtocolVersion` 8→9.**
  - Covered: the JSON field lists in `internal/farmwire/pairing_test.go`, the protocol strings in the `farmlisten` tests (`relay_test.go`, `state_test.go`, `socket_test.go:63`), and the doc in `farmwire/doc.go`.
  - Readers outside the wire types are only `farmserve/runsession.go`, `farmserve/runner.go` and `gatecli/farmattempt.go`. A search showed the other `BuildKey` hits, in `hubreconcile`, are an unrelated symbol.
  - Stale: the failure message at `socket_test.go:64` still says "protocols 1 and 8".
- **`farmRunRequest`, `runFarmAttempt` and `farmBuild` now take or return `farmBuildStep`.** Covered: every caller (`farmroute.go:315`, `:354`, `:364`) and both test files. No other test calls them.
- **`gaterun.Attempt.FirstPassed`.** Covered: only `farmserve/runner.go` sets it, and every other caller gets the zero value. The `gaterun/doc.go` line is added.
- **`layOutTree` now returns `(bool, error)`.** Covered: its only caller is `runSession.run`.
- **New kept-build cache item (`itemKeptBuild`, `buildStoreItems`).**
  - Covered: `DefaultCacheBoundMB` doc, `ramRoot.boundMB` doc, `cacheItems` doc, `farmserve/doc.go:113`/`:123`, `removeItem`, `trim_test`.
  - The server-start sweep (`ramroot.go:88`) removes `builds/`. Its comment lists what stays and is still true.
  - Not covered: `docs/gate-farm.md:117-122` ("What a run sends") lists the tree stores as the farm's RAM-root state under the cache bound and does not name kept builds.
- **`shared_build` farm behaviour ("builds once per call").**
  - Covered: `docs/dotnet-hub.md`, `docs/overview.md`, `gatecli/doc.go`, `gateslot/template.yaml` (both places), `pattern/PATTERN-gate-slot.md`, `farmserve/doc.go`.
  - Not covered: `docs/gate-farm.md:144-145` still says a `shared_build` tier's farm run "runs the hub's build there first", with no mention of the reuse.
- **New `lymdirs` names (`FarmRunBuildName`, `FarmRunBuildIncomingName`, `FarmBuildStoreDirName`).** Covered: each is defined once and used through the constant (PATTERN-lym-files). The symlink copy goes through `fslink` (PATTERN-lym-files, fixed in `1ea5f5647`).
- **PATTERN entries.**
  - The directive declares no PATTERN changes, so nothing is owed.
  - `PATTERN-gate-farm` (rule and background) still holds: no new file travels.
  - `PATTERN-gate-slot` background is updated.
- **Commit messages.** Neither commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. The answer key is no bug fix, so no `Root-Cause:` trailer is owed.

## Findings

1. **LOW · consistency · `docs/gate-farm.md:144`.** The farm doc still says every `shared_build` farm run runs the hub's build first, which no longer holds once an earlier run of the call kept the build. Evidence: `docs/gate-farm.md:144-145`. The other docs the diff updated say "once per call on the farm" (`docs/dotnet-hub.md:10`, `docs/overview.md:1094`).
2. **LOW · consistency · `docs/gate-farm.md:117-122`.** The "What a run sends" section names the hubs' tree stores as the farm's RAM-root state under the cache bound, trimmed whole, but not the new kept builds. Evidence: `docs/gate-farm.md:122` beside `farmserve/doc.go:113`, which the diff updated to add "and kept builds".
3. **NIT · consistency · `internal/farmlisten/socket_test.go:64`.** The assertion now checks "protocol 9", but its failure message still reads "want a refusal naming protocols 1 and 8". Evidence: `internal/farmlisten/socket_test.go:63-64`.

## Tool calls

1. grep for stale wordings, the old protocol string and other test callers: the manifest had no repo-wide search.
2. Narrower grep for stale build wordings, the PATTERN.md lines and the `PATTERN-gate-farm` background: the background was not in the manifest.
3. Read `pattern/PATTERN-gate-farm.md` and the `farmserve/doc.go` sweep lines: to check whether the background's rule covers kept builds.
4. grep for sweep docs and other readers of the wire fields: the manifest had no readers outside the diff.
5. grep for other cache-bound and tree-store descriptions: to find docs the diff did not touch.
6. Read `docs/gate-farm.md:112-150`: the farm's user doc was not in the manifest.

I created no throwaway repository.
