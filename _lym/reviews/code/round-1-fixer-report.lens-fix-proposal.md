```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F2, F3, F4).

Findings:

1. **LOW** — F2, `farmdotnet_integration_linux_test.go` record check. The `RunDir` expectation is `filepath.Join(rig.prime, farmDotnetDir)`. It is derived from the rig, not a literal, though the review asked for a literal read from a passing run's log. The path is per-run temp, so no fixed literal exists, and the derivation is independent of the code under test (`resolveRunDir`). The red-check run printed `RunDir:broken` against the failing check, so the assertion does catch a wrong directory. This is a sound adaptation, with a small risk: if the rig's `prime` ever stops being the gate's worktree root, the check would break. Nothing to change.

2. **LOW** — F2, `Command` literal `"dotnet test '"+farmDotnetTestProject+"'"`. It pins the gate's shell quoting of the target. The quoted form was observed in the real record, so the check is correct today. The check will fail if the renderer's quoting changes. That is the intended strictness, not a defect.

3. **LOW** — F3, restored row "a pytest tier that writes no JUnit file is no verdict". The red-check was run: with `ResultsWhole: resultsWhole || true` the row failed (`noVerdict = ""`). The row ran inside `TestFarmFlowsOnOneLiveFarm`, so the restored cost is about 0.03 s. No flaw in the proposal.

4. **LOW** — F4, summary table. The "Setup and wait" column is derived as test wall minus the subtest lines. For `TestFarmFlowsOnOneLiveFarm` the listed subtests sum to about 57 s of 58.5 s. For the single-run tests (Python, umask, listen, lifecycle, pair) the whole time is shown as "setup", although it includes their run. The prose says "setup and wait", and the "none" subtest cells signal that no split exists. The sentence "the .NET test spends two thirds of its time before its first run" holds for .NET only (40.5 of 59.9 s). The figures come from a call in which an unrelated test failed, and the table notes this.

5. **MEDIUM** — F1, left unfixed by the fixer. This is outside my lens, since it is not a proposal carried out, but it is relevant: the review's first candidate (put `rig.restore(t)` back) was tried and did not stop the crash. 3 of 6 runs still crashed with the local run and the restore both in place. The proposal is therefore shown wrong as a fix; the crash is not caused by the cut flow. The summary's added sentence states this accurately.

No BLOCKING findings. No throwaway repositories created.

Tool calls; none; the context already held every file and diff the lens needed.
