```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests, covering the tests of the diff `eba83180a..HEAD`.

Per behaviour, the test that pins it:
- The range has no behaviours to pin. `git rev-parse HEAD` printed `eba83180a793ce904f51492a268cdbab3f64e894`, which is the range's base. `git diff eba83180a..HEAD` printed 0 lines, and `git log` over the range listed no commits. The diff adds and changes no function, branch, output or stencil, so it needs no new test row.
- The change description claims each test checks that the chosen fragment's line is present and the other fragment's line is absent. That holds today:
  - `TestDarnSpec`'s ungated row (`internal/darnengine/spec_test.go:128,130`) wants `ungatedTestStep` and does not want `gatedNoGateStep`.
  - Its gated row (`spec_test.go:156,158`) wants `gatedNoGateStep` and does not want `ungatedTestStep`.
  - `TestWire_DarnRecipe` (`internal/loomcli/wiring_darn_test.go:345-347`) swaps `wantStep` and `absentStep` the same way.
- The reported-failure wording in item 1 of `darn-fragment-make-change-gated.md` has no test. That is static stencil prose, exempt under the lens and under `PATTERN-test-speed` (`pattern/PATTERN-test-speed.md:292-295`). It also came from `41c7557e0`, outside this range.

Findings: none.

Tool calls: none. My context already held what this lens needed.
