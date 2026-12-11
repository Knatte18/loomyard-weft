```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each change in the diff to the goal points of the decision record, which is the only answer key.

**Decisions (the board entry under `## Goal`; the record has no `Added after Discussion` entries):**
- G1: read the adopt hold inside the pause record's update, so the hub-wide lift judges bolt-hold entries against the hold as it stands under the lock (`_lym/discussion/decision-record.md:4-12`).
- G2: the slug-resume refusal has the same read-then-act shape and is covered by the same fix (`decision-record.md:10`).

**Changes, each mapped:**
- C1: the `liftEntries` pick closure now calls `readResumeHold` under the lock, and `hold.Standing` drives `kept` and `replacementHoldEntries` from that read (`internal/tenderengine/resume.go:164-168`). Traces to G1, and to G2 through the in-lock refusal.
- C2: the new helper `readResumeHold` (`resume.go:193-208`). Forced by C1, because one hold-read-and-refusal now serves two sites.
- C3: the slug pre-check before `Clear` stays, now always reading the record for a non-empty slug (`resume.go:147-157`). Forced by C1 and G2: it keeps the existing guarantee that a refused slug normally has nothing cleared.
- C4: the `Deps.PullBolt` seam and its call before the lock (`resume.go:142-146`, `report.go:109-110`), the split of `pullBolt` from `boltHoldState` (`internal/tendercli/runintents.go:198-232`), and the wiring in `internal/tendercli/deps.go:139`. Forced by C1. The old `boltHoldState` pulled the Bolt, so moving that seam under the lock as-is would run a network pull while holding the pause record's lock. The split keeps the fix from adding that regression, and the change description explains it (`_lym/landing/summary.md:22-26`). It is not unrequested scope.
- C5: doc-comment updates in `internal/tenderengine/doc.go:59-60`, `report.go:111-112` and `resume.go:128-129`. Forced by C1 and C4, because the old comments would be stale.
- C6: two new `TestResume` rows (`internal/tenderengine/resume_test.go:580-619`) and the second commit `edb37895`, which narrows the hub row to `p2`. Forced by C1, as regression coverage of the race.

**Decisions, each mapped to the changes that build it:**
- G1 is built by C1 (with C2, C4, C5 and C6 in support).
- G2 is built by C1 and C3.

**Findings:** none. Every change traces to G1 or G2 or is forced by a change that does. No decision is left unbuilt, and no commit carries a `Pattern-Departure:` trailer, nor does any change need one.

I made no tool calls and created no throwaway repositories.
