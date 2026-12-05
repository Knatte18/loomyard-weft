```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I listed what reads or describes it and checked whether the diff leaves any of it wrong.

**Per change: the affected set, and whether it is covered**

- **`farmkit.StartOnFreePort` now delegates to the new `StartOnAddressFrom`** (`internal/testkit/farmkit/farmkit.go:197-226`). The signature is unchanged. Callers: `internal/farmserve/handoff_integration_linux_test.go:29`, `internal/farmserve/update_integration_linux_test.go:75,139`, `internal/gatecli/pair_integration_linux_test.go:107,322`, `internal/gatecli/farm_test.go:116,156,215`, `internal/farmlisten/support_test.go:15` (as a function value) and `internal/testkit/farmkit/farmkit.go:285` (`ConnectFarm`). The draw, the 5-attempt bound and the EADDRINUSE-only retry match the base loop, which drew with `FreeAddress`. Covered.
- **`farmkit.StartOnAddressFrom` is a new exported symbol.** Its only callers are the two `TestUpdate` subtests at `update_integration_linux_test.go:278,400`. No doc, `PATTERN.md` entry or pattern background file names it, and none needs to: under `PATTERN-test-isolation`, shared test support belongs in a `testkit` kit, which is where it is. Covered.
- **`farmkit.StartListener` loses its two `TestUpdate` callers.** It is still used at `internal/farmlisten/support_test.go:14`, so it is not left dead. Covered.
- **`addressBelowEphemeralPorts` now takes `testing.TB` instead of `*testing.T`.** It is file-local, and its only uses are `update_integration_linux_test.go:278,400`, both passing it as the `draw` function value. Its doc comment (`update_integration_linux_test.go:100-104`) still holds. Covered.
- **The `ACPUWatchdogQuit` row's binary changes from `busy.test` to `busyspin.test`.** The row's `quits` and `line` match the built name (`runner_integration_linux_test.go:447-452`). The only other mention of `busy.test` in the repository is `docs/research/gate/septim-farm-tmux-tier-2026-12-02.md:130`, a dated research report of a past run. That falls under the measurement-report exception, so it is not stale. The shared comment at `runner_integration_linux_test.go:432-433` ("a copy of the shell under such a name is one") still describes the `AMemoryGuardKill` row and stays true. Covered.
- **New command `internal/farmserve/testdata/busyspin/main.go`.**
  - Go tooling skips `testdata`, so neither `PATTERN-test-only-code` nor the build's `./...` patterns reach it.
  - At 18 lines it is far under `PATTERN-file-length`'s cap.
  - `for range int` needs Go 1.22, and `go.mod` declares `go 1.26`.
  - It travels to the farm as part of the tree, which `PATTERN-gate-farm` allows.
  - Covered.
- **The seccomp probe's inline build moves to `buildTestdataCommand`** (`runner_integration_linux_test.go:166-174, 301`). The output path, the `CGO_ENABLED=0` setting and the source path are the same as the base's inline build. No other site built it. Covered.
- **Commit trailers.** The range carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and needs none: the `ACPUWatchdogQuit` row's assertions (`holds`, the `quits` check at `runner_integration_linux_test.go:504-509`) are not loosened, only renamed to match the new binary. The two `Root-Cause:` trailers are judged under the handler's and code-correctness's review. The branch declares no PATTERN changes, and its diff touches no `PATTERN.md` or `pattern/` file.

**Findings:** none.

**Tool calls**

- One grep for `busy.test`, `StartOnFreePort`, `StartOnAddressFrom`, `seccompprobe` and `addressBelowEphemeralPorts` across Go, markdown and yaml files, plus the `go` line of `go.mod`. My context lacked the docs and research reports that mention the renamed binary or the changed helpers, the callers outside `internal/farmserve`, and the module's Go version, which the new `for range int` and `GOMAXPROCS` use depend on.

**Throwaway repositories created:** none.
