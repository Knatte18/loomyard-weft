```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for F1 (send paths), F2 (docs and refusal wording), and F3 and F5 (`circlingDeps` constructors and `arbiterHold` readers).

Findings:

- **LOW**, `internal/shuttleengine/run.go:1834`, the new `gateHoldRefusal` call in `sendVerified`: the conditioned send does not go through it.
  - Evidence: `typeVerified`'s doc comment says the conditioned send "reaches this function directly". `conditionedsend.go:50` builds a `sendContext` for the strand with `r.newSendContext(state, runDir)` and does not call `sendVerified`, so the hold check does not cover it.
  - F1's premise is "a line typed after the gate entry has started". That path could still type then.
  - I did not read `conditionedsend.go` beyond that one line, so I can't say whether it can reach a gate-held writer.
  - The review's fix named only `sendVerified`, so this is a gap outside its scope.

Sets that are covered:
- **F1:** every other `sendVerified` caller passes through the new check: `Run.Send`, `Runner.Send`, `session.go:61`, and `send.go:701` and `send.go:1040`. Only `Runner.SessionIdle` reads `gateHolds` directly, and it was already guarded. A recordless send has an empty `runDir`, which `gateHoldRefusal` skips.
- **F3 and F5:** `circlingDeps` is built in exactly two places, `circling.go:351` and the test fake at `circling_test.go:79`. Both set `arbiterCallerErr`, `arbiterHold` and `now`. `arbiterHold` has one reader, `settlerRefusal` at `circling.go:257`. No `arbiterHeld` references remain.
- **F2:** the three texts that carry the wait-for-hand-back wording are updated: the refusal constant, `orch-role.md:185` and `role-autonomy.md:75`. The other "hands the stop back" and deadline hits are unrelated subsystems.

No other findings.

Calls made (3 of 6):
1. Grepped `circlingDeps{`, `arbiterHeld` and `arbiterHold` across the Go files, because my context had no repo-wide view of the constructors and readers.
2. Grepped the markdown, Go and yaml files for the arbiter-hold and deadline wording, because my context had no search for other copies of the refusal wording.
3. Grepped the non-test Go and markdown files for `gateHold*` and `gate-hold`, because my context had no search for other readers or writers of the hold.

No throwaway repositories created.
