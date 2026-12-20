```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fix carried out as proposed (F1, F2, F4; F5 was changed, so it is outside this lens).

no findings

- **F1:** `shuttleengine.ConfigSpec().Name` is the same `"shuttle"` value the literal held (`internal/shuttleengine/config.go:174`), so nothing changes in behaviour.
- **F2:**
  - When the beat does not decide, a session error still comes back as before.
  - If the beat is far in the future and the session write is fresh, the child now reads live where it read not live before. That reading is the right one.
  - `strandSeenSinceNone` now stats the marker before reading the records. A marker rewritten between the two can at worst read "seen", which costs one probe pass and leaves no state wrong.
- **F4:** the new wording in `passes.go`, `dobbyengine/doc.go` and `driveFacts.driverLive` matches what `DriverLive` reads.

I made no tool calls and created no throwaway repositories.
