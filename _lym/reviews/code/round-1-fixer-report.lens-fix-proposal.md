```yaml
lens: fix-proposal
outcome: reported
```

Task: as the fix-proposal lens, challenge the change F1 proposed, which the fixer carried out as written.

No findings.

F1's change edits the list in `agentActivityFor`'s doc comment to read "a held drift capture marker, capture lock or compare marker".
That matches the order and set of paths `driftengine.Active` probes at `internal/driftengine/spawn.go:448`: `CaptureMarker`, `CaptureLock`, `CompareMarker`.
I found no case where the new text is wrong.
A capture holds the marker shared through its whole run, not only during its slot wait, so "held" stays true throughout.
The marker is a flock, so the comment's later sentence that a lock a dead process left reads free still holds for it.
That comment's sentence "read from their marker, lock, status or record files" also still covers it.
The line stays under 120 characters, and lint-comments passed.

I made no tool calls and created no throwaway repository.
