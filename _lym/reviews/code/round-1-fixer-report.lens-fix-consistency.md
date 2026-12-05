```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set against its surroundings.

1. **LOW** — `internal/hubevents/event.go:61` (`KindRunNotice`) and `:73` (`ClassRunNotice`), twins of F2.
   - Both docs define a run notice as "a dead driver, a usage limit, an API-error stall or a quiet child".
   - `gatehold.go` now records the gate-hold line under that kind and class, which is none of the four. `docs/overview.md` says "The gate-hold notice is a run notice that always wakes the orch."

2. **LOW** — `internal/hubevents/event.go:75` (`ClassLanding`), twin of F5.
   - The doc says "ClassLanding is the notice of a run that landed."
   - A landed motif run's notice is now `ClassHandBack`, so it needs "bar a motif run's Sketch line". `ClassHandBack`'s doc ("a driver's hand-back… or an ended run") names the Sketch line only loosely.

3. **LOW** — `internal/dobbyengine/template.yaml:20` and `internal/dobbyengine/doc.go` ("The batched report"), twins of F2.
   - The template says `orch_wake_batched` lists classes that go to the report "instead of waking it at once". Its always-wake list is "a hand-back, a chase and a motif run's Sketch line".
   - `doc.go` says of batchable classes that "an event whose class it lists is batched".
   - With `run-notice` listed, the gate-hold notice still wakes. The fix states that in the gate-hold section of `doc.go` and in `docs/overview.md`, but not in the template text a user reads when setting the key.
   - The separate mention of the Sketch line in the template is still true, though it is now one of the hand-backs.

4. **LOW** — `internal/dobbyengine/parked.go:23` (`ParkState.CapNoticed`), twin of F2.
   - The doc says it "reports whether the notice of Resumes reaching the cap went out."
   - `noticeParkResumeCap` now also sets it when the notice is only recorded as batched and no line goes. Its recovery log, "resume-cap notice went out and is recorded", reads the same way.

Tool calls (3 of 6):
- grep for "every run event", "sketch line" and `orch_wake_batched` across `internal`, `docs`, `pattern` and `cmd`: sibling statements outside the files already in context.
- grep of `internal/beamcli` and `internal/hubevents` for the event recorder and class text, plus `CapNoticed`: `hubevents` and the `CapNoticed` declaration were not shown.
- read of the `event.go` constants, `template.yaml` lines 18-24, part of `hubevents/doc.go` and the overview paragraph: the full text of those lines was not in context.

No throwaway repositories created.
