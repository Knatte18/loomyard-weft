```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (lens `fix-code-correctness`).

no findings

- **`areaStanding(judge, hubPath)`:** the inside test, the config-dir errors and a failed process scan (cached by the judge and returned wrapped) answer as before. Off Linux it returns before it uses the judge.
- **Callers:** `areaBoot`, `RefuseSpawnOutsideArea`, `SlackGeometry` and `wireSlackRelay` each make a fresh judge per call, so no reading outlives a call. `liveHubGeometries` shares one judge across one loop and returns on the first error. The earlier search showed no test caller of `SlackGeometryOf` or `areaStanding`, and `go vet` passed on the changed packages.
- **`EachReadOrWriteJudgesEveryHubByOneCheck`:** each of `Live`, `Record` and `RecordArea` judges at least two seeded entries. With the per-hub defect in place the row failed with counts 3, 2 and 2.

I made no further tool calls.
