```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I trace each change in the diff to the goal points of the board entry, and each goal point to the changes that build it.

**Decisions** (the decision record has no plan and no `Added after Discussion` entries, so the decisions are the goal points of the board entry under `## Goal`):
- G1: when its park lifts, release a part that the raddle filing filed draft because it stood under a park, so that every raddle-filed task reaches the queue.
- The paragraph about the arbiter's ruling on F3 explains why this run exists. It asks for no change of its own.

**Per change:**
- C1, the new `releaseUnparkedRaddleParts` and its call in `boardCriticalSectionRollingBack` (`internal/boardengine/raddlefile.go:237-273`, `internal/boardengine/board.go:207-211`): traces to G1.
- C2, the refusal of a park lift over a draft task while the raddle store is unreadable (`raddlefile.go:262-265`): forced by C1, because the release cannot be judged without the store. It reaches hand-made drafts too, and the summary owns this under `To check by hand`. It mirrors the slug rule `checkNewSlugs`, so this lens raises no finding on it.
- C3, the subtest `LiftingAParkReleasesTheRaddleFiledDraftsItHeld` (`raddlefile_test.go:466-495`): forced by C1.
- C4, the prose: the doc comment of `boardCriticalSectionRollingBack` (`board.go:110-111`), `internal/boardengine/doc.go:315-317` and `:484`, the doc of `FileRaddle` (`raddlefile.go:106-108`), `internal/loomshed/doc.go:193-194`, the doc of the Raddle-File `Call` (`loomshed/raddlefile.go:131`), the text of `raddleFiledNotice` (`loomshed/raddlefile.go:615`) and the doc of `offerDrafts` (`internal/autonomyengine/release.go:187-188`). Each is forced by C1: each said a parked part stays draft, which C1 made stale. The Goal quotes the arbiter's line that the docs stay as they are, but that line ruled the earlier run, and this run reverses its gap.
- No change traces to nothing.

**Per decision:**
- G1: built by C1, with C2, C3 and C4 forced. On the one-machine path it is built in full. Whether G1 holds across the replay path in `replay.go:613-618`, which saves without the critical section, belongs to the correctness and affected-set lenses. This lens raises no finding on it.

**Findings:**

1. MEDIUM, `scope`. Location: `internal/boardengine/raddlefile.go:251-270` (`releaseUnparkedRaddleParts`). The change releases more than G1 asks for. G1 asks to release a part that the filing filed draft *because* it stood under a park. The code instead releases any task that was draft before and after the write, that the park lifted, and that is listed in the store's `Filed`. That reaches parts G1 does not name:
   - (a) Beam-shape parts. Such a filing files its parts draft on purpose until step 4 makes the project a beam. Evidence: `FileRaddle` with `ReleaseParts` false (`raddlefile.go:156-159`), and the doc of `Call` at `loomshed/raddlefile.go:133-134`, "none starts under the parent before its beam exists". A park lifted before step 4 releases these parts.
   - (b) A filed part that was released, set back to draft by hand, and parked later. It is released when that park lifts. `finish` deliberately does not override such a hand draft: its doc at `loomshed/raddlefile.go:559-560` says "a retry releases no task set back to draft since".
   Evidence: `raddlefile.go:253` and `raddlefile.go:266`; the Goal in `_lym/discussion/decision-record.md:4-6`.

No tool calls made; no throwaway repositories created.
