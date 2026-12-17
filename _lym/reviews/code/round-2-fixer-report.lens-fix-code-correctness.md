```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the F1 fix (the settle case in `boundAPIErrorStall` and its new test row) for code correctness.

no findings

- **New switch case:** a re-sent turn's new API error read at time T returns early until 30 s of awake time have passed. After that the usage limit is read: a limited turn stands, and any other ends the run `OutcomeAPIError`.
- **Unaffected paths:** the first bound and the path where no turn starts after the re-send (same offset) behave as before. This includes a later `Wait` that restores the recorded re-send. Pauses during the settle are excluded from the time counted.
- **Existing tests:** rows that assert end times stay on the same-offset path, so the added settle does not move them.
- **New test row:** the limit becomes readable 10 s after the send. Without the case it is read immediately, returns false, and the run ends `api-error`, so the row catches the defect. The parent's red-check run showed that failure.

No tool calls made; my context already held everything this lens needed.
