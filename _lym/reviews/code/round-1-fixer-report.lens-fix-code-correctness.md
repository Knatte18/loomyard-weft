```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (F1 in `machineMoveWayForward`, F3 in the intake test case).

no findings

- **F1:** For a machine-key destination such as `gate`'s moved key, the new `%s` takes `boardDirWayForwardClause` once, after `there`. The non-machine branch still gets the clause only through `defaultLayerWayForward`, so neither branch repeats it. The function's signature is unchanged, and `ValidateMachine` passes its string on as the way forward. F1 adds no test.
- **F3:** With the fix in place, the direct `intakeStep` call concludes the agent, returns the level error and sets `LineOwed`. After `Intake.Level` is restored, `tick` finds no intake record and `triageStep` posts the owed line for `fresh`. With the early return on `levelErr` put back, both assertions failed in the red-check run.

Extra tool calls: none.
