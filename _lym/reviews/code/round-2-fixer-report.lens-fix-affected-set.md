```yaml
lens: fix-affected-set
outcome: reported
```

Task: lens fix-affected-set. I re-ran F1's search, which looks for row-spawned sessions that still leave `RowName` unset.

No findings.

- **F1 coverage:** `samplerengine.SessionSpec` is called only from `internal/loomcli/wiring.go:1428`. That spec reaches `StartSession` only through `samplerRun.ensureSession` in `internal/loomshed/samplersession.go`. `ensureSession` now sets `spec.RowName = r.name`, which covers its three entry paths: the first start, the resume after the strand died, and the restart after a dirty done flag or a pause.
- **Other spawn sites:** the remaining non-test `shuttleengine.Spec{` sites are either ones the review already ruled out or ones the change description lists as filled in earlier rounds. The ruled-out ones are `internal/orchcli/start.go`, `internal/loomcli/driverspec.go`, `internal/dobbyengine/tidy.go`, `internal/shuttlecli/run.go`, `internal/shedarbiter/prompt.go` and `internal/intakeagent/agent.go`. The filled-in ones are `internal/landingshed/prsession.go`, `internal/frictionengine/spec.go`, `internal/mergeresolve/spec.go`, `internal/sheddriver/tacklerprompt.go`, `internal/shedadapters/bouncerverify.go` and the three `internal/websterengine` sites. I did not re-check whether those sites actually set the field. This pass searched for sites, not for how each one assigns `RowName`.
- **Test side:** the test change records `spec.RowName` in `fakeSamplerSessions`, so every start is covered. The assertion sits only on the "first entry" row, which is enough to catch the defect. The fixer's own red-check showed it failing with the line removed.

Calls made (2 of 6):
1. `grep` for every non-test `shuttleengine.Spec{` and `SessionSpec` site, because my context held only the review's sweep result.
2. `grep` for every `SamplerDeps` construction, to confirm no second sampler start path exists.

I created no throwaway repositories.
