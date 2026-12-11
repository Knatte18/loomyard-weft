```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims in card 7's rewritten "File length" paragraph against the code at HEAD.

No findings.

- Package: `dobbyevents.go:4` and `dobbydeps.go:6` are both `package beamcli`. `readLevelOrError` is a `*runAutonomyStamps` method at `dobbyevents.go:45`. So placing `reading` there is valid.
- Size: `dobbyevents.go` is 65 lines and is not in `fileLengthRatchet`; only `dobbydeps.go` is, at 1306 (`filelength_test.go:31`).
- Other edited symbols: `autonomyReader`, `setAutonomy`, `readAutonomy`, `dobbyAutonomy` and `heldRoundReading` live in `dobbyintake.go`, `autonomytoggle.go`, `autonomytable.go` and `dobbyautonomy.go`. They are not in `dobbydeps.go`. The only card-7 edits there are `readLevel` (line 171) and `readLevelInTick` (line 185), so the claim that `dobbydeps.go` stays at or under its entry rests only on those two. That is a requirement on the implementer, and nothing contradicts it.
- The fix says the implementer measures the final count with `wc -l`. The card makes no count claim.

Tool calls:
1. One `grep` for the `func` and `package` lines of the edited symbols in `internal/beamcli`. My context had no location for them, and I needed to know whether `dobbydeps.go` holds any edit site beyond `readLevel` and `readLevelInTick`.

No throwaway repositories created.
