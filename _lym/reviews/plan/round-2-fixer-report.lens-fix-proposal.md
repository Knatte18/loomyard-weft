```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge F11's proposal (the `File length.` paragraph edit in card 7) as the fixer carried it out.

**Finding 1 — LOW — the paragraph routes `runAutonomyStamps.reading` into a file whose header does not describe it.**
- Changed text: card 7 "File length.", "`runAutonomyStamps.reading` is written in `internal/beamcli/dobbyevents.go`, beside `readLevelOrError`".
- `dobbyevents.go:1-2` says the file holds "the seams of the dobby's wiring that carry its run events out of the process: the lines to the orch, the batched report and the hub event recorder".
- `readLevelOrError` fits that header because it is the `Level` seam of `dobbyReportDeps`.
- `reading` is a general reader for `dobbyAutonomy` and `heldRoundReading`, not an event seam. It would make that header inaccurate.
- The code-quality rule "one file, one owning concept" and the file-header contract both apply.
- Either the card should say to widen that header, or put `reading` in a file whose header covers autonomy readers.
- The routing is sound for line count: `dobbyevents.go` is 65 lines and is not in the ratchet at `filelength_test.go:31`.

**Finding 2 — LOW — the budget sentence holds only if `reading` and `readLevel` share one read, which the card does not say.**
- Changed text: "So `dobbydeps.go` keeps `readLevel` and `readLevelInTick` at their present length or shorter".
- `readLevel` (`dobbydeps.go:171-175`) gets its refusal from `AutonomyWithRefusal` and then calls `tellRefusal(slug, refusal, read)`.
- The card gives `reading` the signature `reading(slug) stopclass.Reading`, which returns no refusal.
- So `reading` cannot reuse `readLevel`'s result and must make its own `AutonomyWithRefusal` call.
- It then either duplicates the `tellRefusal` call (a second read and a second episode check per run) or skips it, which would drop the refusal mail for the `dobbyAutonomy` run path.
- Neither route changes the `dobbydeps.go` line count, so the F11 bound survives.
- A reader implementing the card will have to decide this without guidance.
- Fix: say that `readLevel` and `reading` share one private helper, which would sit in `dobbyevents.go`, or that `readLevel` calls `reading`.
- Sharing would also leave `readLevel` shorter, which fits the bound better.

No other breakage found. The `Create` glyph `plan:internal/beamcli#runAutonomyStamps.reading` names a package, not a file, so moving the definition changes no target.

Tool calls:
1. Read `internal/beamcli/dobbydeps.go` lines 150-209: `readLevel`, `readLevelInTick` and `tellRefusal` were not in my context in their current form.
2. Read `internal/beamcli/dobbyevents.go` whole: its header and `readLevelOrError` placement were not in my context.

No throwaway repositories created.
