```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (the fix-proposal lens).

One finding.

**LOW. F7, the new doc sentence on `recordStartFinished`: "Such a start is not launched again, since its session may already have the prompt."**

- The sentence holds only for the shuttle's own retry loop inside one `start` call, so the reviewer's proposal closes only part of what F7 describes.
- `recordStartFinished` still returns `abandonStartup`'s error, which wraps `ErrNotStarted`.
- `internal/shedtransient/shedtransient.go` `Class` maps `ErrNotStarted` to `TransientAgentStart`.
- Concrete case: the Sampler-Session's `StartSession` delivers the prompt and then fails to clear the mark. `transientFailure` in `samplersession.go` returns it as a transient error, the driver re-steps the row, and a second session launches. `ensureSession` in `prsession.go` does the same.
- The first strand has been torn down, so the two sessions do not run at the same time. The harm is that the task is given a second time after the first agent may have acted.
- Fixing it takes a mark or sentinel that `Class` does not read as transient, or narrowing the comment to say the start call itself does not launch again.

I found no breakage in the other proposals. For F2, `markSent` runs only after `offerAnswerer` returns (`internal/relayengine/mailbox.go:328-334`), so a question whose answerer start was killed is read again, as the proposal claimed.

Tool calls (4 of 6), none of which created a throwaway repository:
- A grep for `ErrNotStarted`, because my context did not show who classifies it.
- A grep for the relay's mail acknowledgement, because `mailbox.go` had not been read.
- A read of `shedtransient.Class` and `offerAnswerer`, because neither was in my context.
- A grep for the caller of `offerAnswerer`, because the order of start and `markSent` was not in my context.
