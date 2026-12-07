```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F3 change set.

1. **MEDIUM**, `pattern/PATTERN-owner-machine.md:30`, "The other checks stop their push on either stop without pausing the run, naming what moved."
   - The sentence follows "Any other stop of that check pauses the run and lets the push go", so "either stop" no longer has a clear referent. It can be read as covering every branch stop.
   - Under that reading it is false: `guard` (`internal/loomcli/prepush.go`) still calls `c.pause()` in the non-pusher checks when `verdict.rescue` is empty (parent branch moved, shared branch). The rows `StoppedNamesTheParentBranch` and `StoppedSharedBranch` pin that.
   - The entry also no longer says those checks pause on such stops. `internal/loomcli/doc.go` and the `guard` doc comment both say it.
   - The sentence should name the two cases (ended run, or own branch origin moved, rewound, rewrote or removed) and say that any other branch stop still pauses.

2. **LOW**, `internal/runpusher/newdeps_conditions_integration_test.go:72-74`, rows `...HoldsNoPairWithoutABeam`.
   - The "WithoutABeam" qualifier states the carve-out this fix removed. The new sibling row `ANotFastForwardRefusalHoldsNoBeamPair` asserts the same result for a beam pair.

Tool calls:
- One grep over pattern, docs and `internal` for pre-push stop wording and refusal readers (`run.go`, `parent.go`, `dobbypushsummary.go`): my context did not hold those sites.

No throwaway repositories created.
