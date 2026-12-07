```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were carried out as proposed (F1, F3–F7; F2 was changed, so it is outside this lens).

no findings

- F1 and F3 agree with the code: capture is seven processes and the wait mark eight, and the re-measured figures follow from the new table.
- Not checked: the psmux claims behind F4 and F5 (the notification list and shared server mode). I did not read the external source at `05764f18`, so both rest on the reviewer's reading.

Tool calls:
- Read `SetWaitMark` and `capturePane` in `internal/reedengine/io.go`, because my context held only `resolvePaneInThisSessionLocked` and F3 rests on their full call chains.

Throwaway repositories created: none.
