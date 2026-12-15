```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix applied (F2–F12), looking for a case where one is wrong or breaks something elsewhere.

no findings

- One call: read `internal/viewcli/hubs.go`, `TentingState` and the head of `CodeRunConfinement`, none of which were in my context. I used it to check that every hub without a `Cause` sets `ReadHeader`, so the F4 refusal cannot hit a nil reader, and to check the F7 wording.
- I created no throwaway repository.
