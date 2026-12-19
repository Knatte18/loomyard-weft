```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix-consistency lens over the D9 and support-log change set.

- LOW — D9's heading and its sentence at decision-record.md:121 no longer agree with the changed timing text. The heading reads "Lock tests wait only short, test-chosen waits", and line 121 reads "the waits are real and short". The rewritten body now has both release steps set "a `ReexecLockWait` of one minute". The body explains that the wait returns once the lock frees, so behaviour is right. But a reader who meets the heading and :121 first sees a set wait of one minute called short, which is the stale sibling this lens looks for. Evidence: decision-record.md D9 heading, :121, and the new sentence "The two release steps set a `ReexecLockWait` of one minute…". A fix could narrow :121 to the refusal steps, for example "the refusal steps' waits are real and short", or retitle D9 to say that only the waits a step waits out are short.

Nothing else in the change set disagrees with its surroundings:
- Criterion :195 says "each with a short injected wait" for the refusals, which still holds.
- The criterion's 500 ms sleep cap matches the 100 ms hold.
- Support-log :63 now matches the Rationale on sleep counting and on there being two fresh-start subtests.
- No other place in either file cites the old 400 ms wait.

Further tool calls: none. Throwaway repositories created: none.
