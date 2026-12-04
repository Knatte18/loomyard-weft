```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens of the review range `17db0a45..HEAD`.

**Affected set, per change**

1. **`aptStandIn` moves from the `farmserve` tests to `farmkit.AptStandIn` (the signature changes to `testing.TB`).**
   - Callers: `apt_integration_linux_test.go:105, 127, 180, 227` and `connection_integration_linux_test.go:21`, all updated. The new caller is `gatecli/farmdotnetrootmode_integration_linux_test.go:30`. Covered.
   - A grep of `.md`, `.go` and `.yaml` across the repo finds no doc or stencil that names the old helper. Covered.
   - The `farmkit` package doc (`farmkit.go:4-5`) and the `farmserve` test file header (`apt_integration_linux_test.go:1-3`) are updated. Covered.
   - The log-line constants' comment ("as the stand-in for apt-get writes them") and the `runsOf` doc still hold. Covered.
2. **Recordings path: `farmkit` now resolves `internal/farmserve/testdata/apt-get` from the module root.**
   - `farmserve`'s `aptRecordingsDir = "testdata/apt-get"` (`apt_integration_linux_test.go:31-32`) stays, because `recordedAnswer` (`apt_integration_linux_test.go:336`) and the contract test read it.
   - The diff adds a second constant for the same directory in `farmkit/apt.go:17`, so two constants in two packages now name one path. **Not covered.** This is finding F1 below.
   - `SOURCES.md` ("the farm server's installer stand-in gives") still describes the recordings correctly. Covered.
3. **Mode `0o755` → `0o700` and map-ordered writes.**
   - The program is read only by its own runs, which are the `farmserve` installer tests under `StartFarm` (mapped to the test's uid) and the root-mode server (namespace root mapped to the test's uid). No test asserts the mode. Covered.
4. **`startRootFarm` passes `-test-apt-get`.**
   - `startRootFarm`'s only caller is `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests`, whose doc is updated.
   - `lymbin.StartRootFarm` passes the argv through unchanged.
   - The flag's reader is `serve.go:176-177`, where a non-empty `AptGet` skips the `apt-get` default. Covered.
5. **Repository rules.**
   - PATTERN-test-stand-ins ("one stand-in per boundary, shared through a kit"): the move fits it.
   - PATTERN-test-isolation (kit imports): `farmkit` adds only `scankit`, which uses the standard library only. OK.
   - PATTERN-code-conventions ("one named constant"): violated, see F1.
   - The `PATTERN-gate-farm` background line "`internal/testkit/farmkit` drives both ends in tests" stays true.
6. **Commit message and departures.**
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and none is needed.
   - The directive declares no PATTERN changes, so nothing is owed there.

**Findings**

- **F1**
  - Severity: BLOCKING
  - Class: consistency
  - Location: `internal/testkit/farmkit/apt.go:17`
  - Summary: the diff declares the apt-get recordings directory a second time, as `farmkit`'s `aptRecordingsDir = "internal/farmserve/testdata/apt-get"`. `farmserve`'s `aptRecordingsDir = "testdata/apt-get"` stays for `recordedAnswer` and the contract test. PATTERN-code-conventions requires a path that can go stale to be "one named constant, declared once and referenced everywhere". If the recordings move or are renamed, `farmserve` would fail where it reads them, but the `farmkit` copy would fail only at a stand-in run's `cat`, far from the cause.
  - Evidence: `internal/testkit/farmkit/apt.go:17`, `internal/farmserve/apt_integration_linux_test.go:31-32,336`, and `pattern/PATTERN-code-conventions.md` "Named constants".
  - Fix: export the directory once from `farmkit`, as a function resolving it from the module root or as an exported constant, and have `farmserve`'s `recordedAnswer` and contract test use it. Alternatively, move the recordings and `SOURCES.md` under `farmkit`'s own testdata and have both packages reference that one constant.

No throwaway repositories created.

Tool calls:
1. Grepped `.md`, `.go` and `.yaml` for `aptStandIn`, `AptStandIn` and "stand-in for apt-get", read `SOURCES.md`, and grepped PATTERN for `farmkit`. The manifest had not searched docs or rules for references to the moved helper.
