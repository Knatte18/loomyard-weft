```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1–F5 proposals as the fixer applied them.

**LOW — the F2 abort does not withdraw a refusal whose post succeeded but whose id was never adopted**
- Changed text: `abortHandoff` in `internal/orchengine/watcher_replies.go`, which tests `st.DeferRefusal == DeferRefusalSent &amp;&amp; st.RequestID != 0`.
- Case: `postDeferRefusal` sets `DeferRefusalSent`, and `sendStep` saves `Pending` while `RequestID` still holds the note request's id. If `Post` succeeds and the save of the new id is lost, or the watcher dies, `Pending` stays set with `RequestID` pointing at the note request.
- `abortHandoff` then calls `MailReadAt` on the note request, which is read, so it withdraws nothing. The unread refusal stays in the orch's mail after `toIdle`, which is the stale-mail outcome F2 describes.
- It is narrow. The code already adopts such a post from the journal at the next tick, and the abort fires only on a question or a timeout inside that window. The review's own fix excludes this case, so I would accept it.

No other findings. I could not build a failing case for F1, F3, F4 or F5.
- F1: a lost withdraw answer is covered by the `MailWithdrawn` fallback.
- F2: the abort clears the resume-line mark through the same helper, and a failed call keeps the phase.
- F3: the clear-and-save helper writes only when the flag changed.
- F5: the "differs from the note request" check cannot pass when the code reposts the note request, since the two bodies would then be identical.

Throwaway repositories created: none.

Tool calls made: none. My context already held every changed file.
