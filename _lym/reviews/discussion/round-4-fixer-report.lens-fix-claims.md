```yaml
lens: fix-claims
outcome: reported
```

Task: check that every claim the round-4 fix added or rewrote holds against the code at HEAD (fix-claims lens).

Findings:

1. **LOW.** Support log, "Carrier (round 4)" bullet: "`DriverBounded` … is asked only of a non-empty transient class, so it never sees this stop."
   - What's wrong: at `internal/shedverbs/loop.go:484`, `leftToDriver := loop.LeavesToDriver != nil && loop.LeavesToDriver(shedengine.TransientClass(transient))` runs before the `transient != ""` check on line 485, so `DriverBounded("")` is called for this stop.
   - What still holds: the conclusion, because the `transient != ""` guard is what prevents the re-step.

2. **LOW.** Support log, same bullet: "`LeavesToDriver` re-steps any class its driver does not bound".
   - What's wrong: `LeavesToDriver` re-steps nothing. Per `loop.go:484-489`, the loop makes one immediate re-step of a transient class that `LeavesToDriver` does not claim, and only once (`!restepped`).
   - Related wording: D3's "the loop re-steps every transient class its driver does not settle" leaves out the single-re-step bound.

3. **LOW.** D3 Slack bullet (claim taken from the review): "`refusedStart` puts the approve command last, after tenter's output".
   - What's wrong: in `internal/shuttleengine/tenter.go:259` the message continues after the approve line with `; for any other refusal, fix what tenter names`, so the approve command is not last.
   - What still holds: the claim that the 200-character cut drops the command, because tenter's output (`%w`) comes before it.

4. **LOW.** D6: "The Slack relay mentions the operator only on a first line that opens `slackengine.KnockOffPrefix`".
   - What's wrong: `knockOffHeader` mentions on `header.IsKnockOff()`, which also accepts `LegacyKnockOffPhrase` (`internal/creelengine/slackpost.go`, `IsKnockOff`). So "only" leaves out the legacy phrase.
   - What still holds: the conclusion, because the line D6 prescribes uses the current prefix.

Claims checked and found to hold:
- `persistFailed`/`RefusalOf` at `run.go:411`.
- The launch error reaches the producer without an `ErrNotStarted` wrap (`open.go:218-221`, `launchWithTenter`), so `shedtransient.Class` gives it no class.
- Kind `producer` comes from `step.go:423`.
- `decideDrive` sends the stop to the tackler and `classOf` gives `unnamed`, except when the build changed or a tackler resume returned.
- `shedengine` deps are fsx, lymdirs, lock and state, so there is no import cycle, and `seam_enforcement_test.go` binds only engine packages.
- The hold writes neither batten's state nor `pause_requested`; only `shedverbs/pause.go:129` sets it.
- `ParseKnockOffHeader` reads a keyless post with any slug word.
- `orch-role.md:212` counts the entry's step left to the operator.
- The `RuleBudget` rows named exist, and the deferred row at full fails on unchanged code.
- `shedarbiter` renders `loom-template-arbiter`.

Tool calls:
- `tenter.go:660-698` plus a grep of `run.go`: how the launch path returns a tenter refusal and whether it wraps `ErrNotStarted`. Not in my context.
- Grep for `launchWithTenter` callers, `shedarbiter` template use and the `shuttleengine` import tests: whether the error reaches the producer unwrapped, whether `TestPrompt` renders the arbiter stencil, and whether an import rule forbids `shedengine`. Not in my context.
- `open.go:214-224`, the enforcement test's header and the stencil name in `prompt.go`: to confirm the previous call's leads.

No throwaway repository created.
