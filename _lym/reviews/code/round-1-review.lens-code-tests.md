```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I reviewed the tests in the diff: the critical behaviours it adds or fixes, the tests that pin them, and any narrow tests it adds.

**Critical behaviours, each with the test that pins it**
- The diff adds or fixes no production behaviour. Its one hunk changes the failure message of `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` in `internal/gatecli/farmdotnetumask_integration_linux_test.go:30-34`. The message now prints `rig.records(t)` and the gate output `out`.
  - That is diagnostic output, not a critical behaviour. A broken message lands no wrong code, loses no data and corrupts no record or run state.
  - The lens asks for no pinning test, so there is none.
- The assertion `record.Host != rig.machine || record.Passed != 2 || record.Failed != 0` is unchanged, at `farmdotnetumask_integration_linux_test.go:30`. The test name still matches what it checks: the run passed both tests on the farm.
  - Nothing is loosened, so the rubric's "Loosened checks" and "Tests still check what they say" sections raise nothing.

**Narrow tests the diff adds:** none. The diff adds no test function, only an argument to an existing `t.Errorf` and a comment.

**Redundancy and economy:**
- No new assertion on static prose: the change prints output and asserts nothing about its wording.
- No tautological expected value: the expected values are the literals 2 and 0 and `rig.machine`, the farm the rig started.

**Findings:** none.

**Tool calls:** none made. The context already held the diff, the test file, the rig helpers (`dotnetFarmRig.gate` and `farmRig.records`) and the rerun paths.

**Throwaway repositories created:** none.
