```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 change in `settleExisting` (`call.go`), its new `TestCall_Rerun` row, and the `doc.go` edit.

No findings.

Cases I ran through the changed code:
- **Strandless marker, same attempt, attempt has a strand, usage-limit wait 5m, deadline already passed:**
  - `markerOwned` is false, so `guid` comes from the attempt record, and `markerOfAttempt` is true.
  - `extendDeadline` extends the deadline, rewrites the attempt record, then writes the marker with the strand and the new deadline.
  - The switch then takes `case attempt.Deadline.After(now)` and attaches for the extended remainder.
  - The local `marker.Deadline` is not updated because `extended && markerOwned` is false, but nothing reads it on this path.
- **Strandless marker and strandless attempt:** `extendDeadline` returns early on the empty `guid`, so nothing is written. The path falls through to the attempt-deadline attach, as before.
- **Marker of another attempt, or no marker:** `markerOfAttempt` is false, so no marker is written, as before.
- **Owned marker:** `markerOfAttempt` is true and `markerOwned` is true, so the behaviour is unchanged.
- **Failing marker write:** `extendDeadline` returns the error after the attempt record was already rewritten. This is the same partial-write behaviour as the owned-marker path, so it adds no new inconsistency.
- **Other callers:** `concludeWait` passes `true` and is unaffected. The signature is unchanged.
- **Test row:** the fixer's red-check, with `markerOfAttempt && markerOwned` standing in for the old behaviour, failed at `call_test.go:936` with the marker deadline unextended. The row therefore fails with the defect in place.
- **`doc.go`:** the new text matches the exits at `call.go:333`, `339-342` and `409`.

No throwaway repositories created. No further tool calls made; my context already held every changed file.
