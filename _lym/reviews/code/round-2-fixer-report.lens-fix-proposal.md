```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- `NewSamplerSession` has one non-test caller, `internal/shedrecipe/entries_samplersession.go:55`, which passes `row.Name`. So `r.name` is the row's name, as the review says. The tests pass `NameSamplerSession`.
- `ensureSession` is the only place the row calls `StartSession`. Both the first start and the resume after a pause or a dead strand go through it, so every start gets the row name.
- `shuttleengine.Spec.RowName` is a plain field with no validation in `shuttleengine`. Setting it on a spec that `Spec()` built cannot conflict with anything.
- The summary edits (the Sampler-Session bullet and the `TestPrepare_ExportsTheResolvedAccount` pointer) match the code, and `lym loom validate-description` returned ok.

I created no throwaway repositories.

Tool calls (1 of 6):
1. `grep` for `NewSamplerSession` and `RowName` in non-test code. My context lacked the caller of `NewSamplerSession` and the `shuttleengine.Spec` field, which are needed to check that `r.name` is the row name.
