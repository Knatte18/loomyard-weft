```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes step by step.

**Cases run**

- **`arbiterInFlightFrom`, `present` false:** returns `{}`, not found, nil, and reads nothing. Correct.
- **`arbiterInFlightFrom`, marker read error or absent marker:** returns `{}`, false and the error unchanged. Correct.
- **`arbiterInFlightFrom`, strandless marker with a deadline:** returns `{Deadline, Alive: true}`, found, without calling `directory`. Correct.
  - The hold's caller enforces the deadline: `arbiterHolds` requires `now.Before(Deadline+noticeReportWait)` (`internal/battenshed/notice.go:387`).
  - A stale strandless marker left by a crashed start therefore stops holding once its deadline plus `noticeReportWait` passes.
  - A resumed `settleExisting` also concludes the attempt and removes the marker through `finish`.
- **`arbiterInFlightFrom`, strandless marker with a zero deadline (boundary):** reads alive with a zero deadline. `arbiterHolds` then fails the `now.Before` check, so it holds nothing. No wrong hold.
- **`arbiterInFlightFrom`, stranded marker with a directory error, a live matching row, or a dead or missing row:** behaves as before the diff. Correct.
  - Before the diff, a strandless marker could match a live row whose GUID is `""`. That path is now short-circuited, which is harmless.
- **`readTacklerAsArbiterMarker`:** moved unchanged. A tackler marker is written only by `recordStartedTackler` with `run.StrandGUID()` (`internal/sheddriver/tackler.go:298`), or by `extendDeadline` with an owned marker's or a run's guid (`tackler.go:170,375`). So it carries a strand in practice, and the strandless rule changes nothing for it. Correct.
- **`writeMarker`, write fails:** returns the error and logs nothing. On success it logs once, then returns nil. Correct.
- **`removeMarker`, remove fails:** returns the error and logs nothing. An absent file is nil from `RemoveArbiterMarker` and is logged as removed, which is harmless. Correct.
- **`settleFresh`, write before the start fails:** returns the error, with no log and no spawn. Same as before. Correct.
- **`settleFresh`, start fails and the removal also fails:** `errors.Join(startErr, removeErr)` carries both. Same error shape as before. Correct.
- **`settleFresh`, start fails and the removal succeeds:** `errors.Join(err, nil)` is `err`. Same as before. Correct.
- **`recordStartedArbiter`, attempt write fails:** returns before the marker write, and the marker stays strandless, now held until its deadline. That matches the "hold stays while the arbiter may still be live" comment at `call.go:357-358`.
  - If the stop then fails, the marker is left strandless, bounded by its deadline.
  - If the stop succeeds, `removeMarker` runs. Correct.
- **`recordStartedArbiter`, marker write fails:** returns the error, and the same stop-and-remove path runs. Correct.
- **`extendDeadline`, empty guid:** returns early, so no strandless rewrite comes from here. With a guid it writes through `writeMarker` and returns the same values as before. Correct.
- **`finish`, removal fails:** returns the error before the envelope write. Same as before. Correct.
- **`RunnerShuttle.Start`, `StartGated` error:** logs a Warn and returns an untyped nil `AgentRun` and the error. This avoids a typed-nil interface. Correct.
- **`RunnerShuttle.Start`, success:** `StartGated` returns a non-nil `*Run` with a nil error (`internal/shuttleengine/run.go:585-591`, and `start`'s contract at `run.go:614-619`), so `run.StrandGUID()` is safe. Correct.

**Findings:** none.

**Tool calls:** none. My inherited context covered every function and branch above.

**Throwaway repositories:** none created.
