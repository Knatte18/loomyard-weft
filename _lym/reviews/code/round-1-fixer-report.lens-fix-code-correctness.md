```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code this round's fix changed (fix-code-correctness lens).

**Findings**

1. **LOW**: `internal/dobbyengine/parked.go`, `noticeParkResumeCap` with the new `parkCapNotices` episode set. The episode ends only when a post and its record both succeed, so a run that leaves the cap first keeps it open.
   - Concrete case: the cap post fails and logs Warn. Before any retry succeeds, a dependency reads pending (`settleParkedRuns` resets `Resumes` and `CapNoticed`), or the run reads unparked (the memory is dropped).
   - At the next cap, a failed post is a new episode in fact, but `EpisodeSet.Fail` logs it at Debug with the old `failed_ticks` count (`internal/logger/episode.go:51`). Nothing in `settleParkedRuns` calls `Recover` or otherwise drops the key.

I found no wrong result, broken caller or ineffective test in the rest of the change set:

- **Session-down check:** `settledForSessionDown` and `judgedParked` handle each failing read by returning the error with `false`. A missing records checkout or a record that does not decode reads as unparked.
- **Resume order:** a spawn failure now leaves the park memory untouched and takes no slot. A failed `updatePark` after a successful spawn leaves the flight recorded, so no second pass is spawned in that process.
- **Close guard:** `resuming(run, inFlight)` covers the pass in flight and both driver locks.
- **Tests:** the new rows and tests were each seen failing against broken code in the transcript.

Outside my lens: with an LLM driver, which holds no Go-driver lock, a hand `lym reed down` between the resume pass's exit and the committed clear of the mark still ends the live driver strand. This follows F1's proposal that a driver strand alone passes, so it belongs to the proposal lens.

Tool calls made: none.
