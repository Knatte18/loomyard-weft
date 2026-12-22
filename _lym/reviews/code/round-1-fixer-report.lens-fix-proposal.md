```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed (F1, F2, F4, F5, F6).

**LOW: F1, the `StopFinishedStrand` call in `gatefixer.Await` and `awaitTerminal`, records usage before the helper's turn has ended.**
The session's closing message can be missing from its cost and token counts.
- Both waits end on the file alone. `Await`'s `classify` returns done as soon as `os.Stat(rec.ReplyPath)` succeeds, and `awaitTerminal` ends once the report is there, with no turn end required. Both poll every second.
- `StopFinishedStrand` reads the transcript at once (`reportRecordedSession`), and `StopStrand` then removes the strand.
- An agent that has just written its reply or report normally still sends a closing message. That message, with its full-context cache read, is then usually not yet in the transcript, or never gets written. Nothing reads the session again.
- A `Wait`ed run is instead finalized at its turn end.
- I inferred the timing from the code and did not observe it.
- The sessions are recorded, so F1 is still resolved. The cost is only a somewhat low figure.

I found nothing wrong with the other proposals:
- **F1, the record moving to `done`:** the orphan sweep removes a `done` record the same way it removed a `running` one, since it protects only relaunching and resumable stopped records.
- **F2:** the sampler's sessions end `stopped`, so keeping the first start adds no inflated `done` span there. I did not read the PR-Review end path.
- **F4, F5, F6:** nothing breaks.

Tool calls:
1. Read `samplersession.go` around the resume and grepped for resume callers, because my context lacked how a session gets resumed.
2. Grepped the sweep wrapper in `run.go`, because the sweep was not in my context.
3. Read `sweepOrphans` in `rundir.go`, because it decides what a `done` record changes.

I created no throwaway repository.
