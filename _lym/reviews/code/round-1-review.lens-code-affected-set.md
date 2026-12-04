```yaml
lens: code-affected-set
outcome: reported
```

The lens was code-affected-set: what the diff's changes force outside the lines they touch.

Per change, the set found:

1. **The failure message changed** (`internal/gatecli/farmdotnetumask_integration_linux_test.go:31-33`). It now prints `rig.records(t)` and `out` in place of the last record.
   - Nothing reads or asserts the message text. A repo search for the test name and the old message text finds only the test file itself (lines 13 and 20).
   - `rig.records` (`farmrun_integration_linux_test.go:292`) and `out` from the `dotnetFarmRig.gate` field (`farmdotnet_integration_linux_test.go`) are used as they are defined, and neither signature changes.
   - Covered.
2. **`_` became `out`** (`farmdotnetumask_integration_linux_test.go:28`). Only the test reads it. Covered.
3. **New inline comment** (`farmdotnetumask_integration_linux_test.go:30`). Nothing else references it.
   - The test's doc comment (lines 13-18) states what the test pins: a pass under the umask. The kept assertion still checks that, so the doc needs no change. Covered.
4. **Repository rules.**
   - Test-only files under `internal/gatecli`: `PATTERN-test-only-code` and `PATTERN-file-length` are not touched, and no tier or `//lym:only` marker changed (`PATTERN-test-speed`).
   - No PATTERN change was declared, and the diff touches no `PATTERN.md` or `pattern/` file.
   - No stencil, spec or doc changed.
   - Commit `fae3018eb` carries no `Pattern-Departure:` or `Loosened-Check:` trailer, and the diff loosens no assertion.
   - Covered.

Findings: none.

Tool calls:
- One grep of the repo for the test name and the old message text, plus a grep of `pattern/PATTERN-test-speed.md`. The context held neither the repo-wide references nor that background file.

I created no throwaway repositories.
