```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix change set (did each set-premised finding get every member covered).

Findings left unchecked: none of the review's findings. Two parts of F7's set were not traced: whether quarry or the hub config loading spawns git inside the format-check and config stages, and the stage sequence of the `--part` path (`checkPartPlan`).

no findings

- F1 (ticker outside the declared list): the ticker scan passed in the parent's gate run.
- F7 (stages that run subprocesses): the PATTERN base read and the rework HEAD read are renamed, and the `go list` stage already says it is a subprocess. The searches showed no exec in the run-record, done-card or seam-test code.
- F8 (work under a stale stage name): `ValidateFormat` and `ValidateRework` both re-report. `Validate` has no index-level checks after the pass, and the `laterImportFindings` call after caller coverage fits the "delete-before-reference" stage name.
- F6 (kinds of `Acquire` error): only an expired deadline gets the timeout wording.

Tool calls used:
1. grep for `validate*` functions and `loadTypedReferences`: the context did not show what runs after the type load.
2. grep of `loomshed` for stage reports and git sites: only `plancontext.go` was in context.
3. Read of `planglyph.go`: needed `validateFormatAfter`, `validateRework` and `validate`.
4. `sed`/grep of `gates.go`: needed the `ValidatePlan` and lens-review paths.
5. grep of `planGatePass` and subprocess sites in `impactset`, `runplan`, `weaverengine` and `patternlint`: none were in context.
6. `awk`/grep of the `planGatePass` tail, `ValidatePart` and `SeamTestReader`: not in context.
