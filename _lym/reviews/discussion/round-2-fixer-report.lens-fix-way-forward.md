```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the fix's ways forward (refusals, steps, rows, tests) against the state they name.

**LOW.** D3's capture-step bullet ("copies each hook invocation's input to a capture file named by the invocation's sequence number") and D2's matching sentence ("each named by a sequence number, so concurrent hooks never interleave and keep their order").
- **Summary:** The record never says where the capture step's sequence number comes from. The capture step is one shell hook command per event, and those can run at the same time. A plan writer has no stated way to hand out a shared, ordered counter safely when they do.
- **Evidence:** D3 lists the capture step as "a hook capture step, set only while recording". The Constraints say the hooks are "shell one-liners and `lym` commands that `settings.json` declares". Nothing in D2 or D3 names a counter, a lock or a clock-based name that would order concurrent invocations.
- **Way forward:** Name the source, for example a nanosecond `date` stamp or an atomic `mkdir` lock, or a `lym` verb that takes the next number.

Every other way forward I checked can be carried out from the state it names:
- **Secret refusal:** a refused recording is recorded again.
- **Scratch-root bound:** an omitted file fails the replay check before a save.
- **RecordEdit criterion:** it is reachable through the D3 stamp-time seam.
- **Fix-review rows:** `fix-review-rejected`'s change deletes a test assertion, so it touches a test file. That puts it past `FixCap.Exceeded`, which reaches the fix review.
- **`fixer-fixed` cap fit:** it routes the culprit row to landing.

Out of my lens (for fix-claims): D2's new bound names only `.lym/`. An agent write to any other git-ignored path also goes unrecorded, because the worktree comparison reads only tracked and unignored files.

I made no tool calls.
