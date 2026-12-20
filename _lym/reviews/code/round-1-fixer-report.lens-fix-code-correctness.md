```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the change set for F1, F3, F4, F6, F7 and the F2 summary edit.

- **MEDIUM**. Changed text: the `PaneStrand` doc in `internal/tenting/tenting.go`, the `labelWords` comment in `internal/tenting/startlabel.go`, and the added sentence in `_lym/landing/summary.md`.
  - The text states a bound one byte off from the code. All three say a hub name of "more than half" the limit gets the plain label.
  - The code tests `len(hub)+len(startLabelSeparator) > maxStartLabelBytes/2`, so a 128-byte hub, exactly half, already gets the plain label (129 > 128).
  - The new test row uses exactly `strings.Repeat("h", 128)` and expects the plain form. Wording such as "a hub name of half the limit or more" matches the code.

I found no wrong result and no broken caller. `LabelText` leaves `StartLabel`'s output unchanged, and `cutLabel` reads the plain form the long-hub branch writes. The F1 assertions and the F3 row both failed with their code broken. F4 added no test.

No further tool calls, and no throwaway repositories.
