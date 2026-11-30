```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the proposals the fix carried out as proposed (F1–F4, F6–F8, F10–F14).

**1. MEDIUM: `internal/pairteardown/skip.go`, the parked branch of `settledForSessionDown` (F1/F3 proposal "a live driver strand alone still passes")**
- Summary: F3's guard protects a resumed run only when its child driver is the Go driver. A resumed LLM-driven child can still be ended by a hand `lym reed down` with no pause.
- Case: `shedrun.DriverLLM` is a valid driver kind (`internal/shedrun/seed_test.go:24`, `:118`). Between the resume pass exiting and the committed clear of the mark, such a driver is only a strand: it holds no Go-driver lock.
- Result: between steps, with the run lock and loop lock free and no batten record, `parkedSettled` returns true (`!state.goDriver && !state.loop`) and ignores `state.driver`. The down then ends the live driver.
- Mid-step, the run-lock wait in `awaitOrPass` still refuses, so only the between-steps window is exposed.
- The same blind spot applies to the dobby's close: `resuming()` in `parked.go` sees only the in-flight pass and the two driver locks. A dependency that reads pending again closes a working LLM driver, which is F4's premise left open for that driver kind.
- The new help text ("a driver strand alone does not hold the down") and the `pairteardown/doc.go` sentence state this as intended.
- Not verified: whether an LLM driver holds the loop lock between steps (the loop check would then cover it), and whether a parked LLM run can be told from a resumed one by `shedrun.ParkMarker`. `probeQuiet` already skips the strand check when that marker exists, so requiring `state.driver == ""` might close the gap without refusing a truly parked driver.

**2. LOW: `internal/dobbyengine/parked.go`, `parkCapNotices` (F2 proposal)**
- Summary: the episode is recovered only after a successful post and record, so it outlives the park it belongs to.
- Case: the cap notice post fails (Warn). A dependency then turns pending, or the run reads unparked, which resets `Resumes` and `CapNoticed`. When the cap is reached again and the post fails, that first failure of the new episode logs at Debug only.
- Evidence: `settleParkedRuns` resets the memory without touching `d.parkCapNotices`, and `EpisodeSet.Fail` warns only on a key with no open episode (`internal/logger/episode.go`).

No other breakage found in the F4, F6, F7, F8, F10, F11, F12, F13 or F14 proposals.

Tool calls:
- One grep of `internal/dobbyengine` for episode persistence (`Restore`/`Ticks`) and of `shedrun` for driver kinds: my context showed neither. No persistence of these episode sets exists, and the LLM driver kind does.
