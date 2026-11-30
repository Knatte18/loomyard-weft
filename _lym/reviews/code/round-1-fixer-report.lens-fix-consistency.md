```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round 1 change set.

1. **LOW**: `goto` help text, the twin of the F11 edit. F11 changed `internal/shedengine/doc.go` to say a recipe may admit a running run, and F9 reworked loom's admission. The `Long` text in `internal/loomcli/cli.go` (about line 520) still says "goto moves a halted run only back ... and refuses a running run." That is wrong for a parked run, which still reads running. `ParkedWayForward` sends the operator to `lym loom goto --to <row>` for exactly that run. `internal/shedcli/cli.go:109` has the same sentence; I did not check whether `lym shed goto` over a loom run is armed with the admission. `internal/battencli/cli.go:456` is right as it stands.

2. **LOW**: `internal/battenshed/innerrun_respawncap_test.go`, the `respawnHarness` doc. It still says "one producer per pass". The F5 change added `producer`/`passOf`, and `AResumeParkedPassSpawnsAChildAlreadyAtTheCap` now reuses one producer over several passes.

3. **LOW**: `internal/battencli/wire_test.go`, the F14 row `ResumeParkedPassedToInnerRun`. It sits in a table that checks that seams are present, but it is a bool, not a closure. When it fails it prints "wire() left this seam nil; want an injected closure present but uncalled" (seen in the red check), which is false. The test's doc comment lists the checked seams and does not mention the flag or why the receiver is built with `resumeParked: true`.

4. **LOW**: `internal/battencli/cancel_test.go`, the `TestCancelVerdict` doc. The rewritten line "A cancel resolves a shed pause, ... an owed push and a park itself." is over the 120-character limit.

Tool calls:
- grep for cancel-aside and "sets the park aside" wording: the other places that list asides were not in context.
- grep for park mark and running-run wording: the package docs and help texts outside the changed files were not in context.
- sed of `internal/shedcli/cli.go`, grep for goto wording, the `runfsm.Aside` doc and the `loomshed` doc: those twins were not in context.
- sed of the `internal/loomcli/cli.go` goto help: only one line of it was in context.
