```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (fix-code-correctness).

no findings

I traced these paths and they hold:
- **`asksForDriftAmend` and its two callers:** a report that fails to parse never reaches it. A need naming another step leaves the failure re-promptable and the stop unmarked.
- **pass_on_cap drift entry:** it is left unwrapped, so it can no longer return a terminal result.
- **`markNeedsParentStop` read failure:** `AwaitsDriftAmend` and `DriftAmendmentsUnread` are both set on the stop before it is saved.
- **`checkDriftAmended`:** a failed read or save refuses and starts nothing. An unread stop stores the current count, clears the flag and refuses, and the next amendment lets the re-step through. `saveRunState` only merges delivered headings, so the early save drops nothing.
- **`parentStepDigest`:** an unread stop that awaits no amendment lists none, with no out-of-range slice.
- **Check order in `reenter`:** the drift refusal now comes before `MapPartition` and `RestampBaseline`. Every other stop kind falls through unchanged.
- **Changed tests:** the fixer's red check showed all three failing with their code broken.

Tool calls:
- `sed` on `internal/weaverengine/record.go` lines 295-360: my context lacked the body of `saveRunState`, which the new early save calls.
