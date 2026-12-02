```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Task: check the fix-consistency lens on the `Board.View` change and the two doc removals.

- The `doc.go:175` and `view.go:89,126` wording still holds. Both say an entry shows its own account only when the modes are absent or the projection was built with none. `readBeamModes` returns nil when `out.BeamModes` is unset or the read fails, so `View` can still pass nil.
- No other text claims the live page shows the entry's own account. The remaining hits are `internal/runprofile/runprofile.go:27` and `internal/runprofile/doc.go:9`, which are about run profiles.
- `doc.go:176` ("board.html shows the same account in each entry's head, from the view projection's account") now holds for the live page as well.

Calls made:
1. Grepped `internal` and `docs` for "served live", "serves live", "no settings read" and similar. I did this to find twins of the removed sentences, which my context lacked.
2. Grepped for `func buildView`. I did this to check the doc comment on its nil `modes` parameter, which my context lacked.

No throwaway repositories created.
