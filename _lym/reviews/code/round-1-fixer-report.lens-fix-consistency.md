```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings.

no findings

I checked these against the changes:
- **Batch-wait record (F1):** the `gatherBatch` doc ("A wait that lasted goes to the run's landing wait record"), `landingshed/doc.go:73`, the `landingwait` kind docs and the `TestGatherBatch` doc all agree with recording only a call that slept.
- **`BatchWaitMin` doc (F6):** the added line agrees with `template.yaml` and `pastLastReview`.
- **Undecodable record (F4):** the new test row agrees with `reportengine/doc.go:139-140`.
- **Trailer (F7):** it names `runs.go` and `timingwaits.go`, the two files the broken-allowlist run reported.

Tool calls:
1. One `grep` over `internal`, `docs` and `contracts` for descriptions of the landing and batch wait record, because my context did not show those twin sites.
