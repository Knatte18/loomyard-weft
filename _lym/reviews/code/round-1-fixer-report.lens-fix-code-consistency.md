```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its siblings, docs and callers.

**Sets left unchecked:** F1's writers of the child status file and F5's changed tests left unrun. I did not rerun either search. F6, F7 and F8 have no set to rerun.

**Findings:**

1. **LOW**: `internal/battenshed/innerrun.go:156`, the `resume` field comment. It still reads "the resume re-step's halt and attempts, across Calls." The fix re-keyed the watch to a stop and added a backoff interval. It updated the twin comment in `innerrun_memory.go:53` to "stop, attempts and interval" but left this one.

2. **LOW**: `internal/battenshed/doc.go:69` and the `TestHaltQuiet_…` doc comment in `innerrun_halted_test.go`. `doc.go` says a quiet halt "has work again once the halt's binary or resume re-step is due." `HaltQuiet` now also reads false when a failed resume stop's status file was written again since the re-step saw it, whether or not a re-step is due. The test comment ("until its binary or resume re-step is due") omits the case too, although the fix added the `AResumeStopWrittenAgainIsNot` row under it.

Outside the change set: `internal/battenshed/innerrun_binaryrestep.go:67` carries the same claim F3 corrected ("a spawn refused as owned elsewhere pauses the run"). The fix did not touch it.

**Tool calls:**
- `grep` for re-step and once-per-halt wording across `internal`, `cmd`, `contracts` and `docs`: my context held only the files the fixer had opened.
- `grep` for driver-at-work and owned-elsewhere wording in the related packages and specs: same reason.

No throwaway repository created.
