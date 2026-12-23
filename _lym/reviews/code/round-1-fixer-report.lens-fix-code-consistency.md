```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 and F2 changes agree with their surroundings and cover their sets.

Findings whose set I left unchecked: none.

No findings.

- **F1:** no other shipped orch text I searched calls the file a note. The remaining "note" hits are other notes (board, exit, move, friction), comments, or the filename `note-template.md`.
- **F2:** the new sentence agrees with `internal/orchengine/doc.go:189-190`. The watcher comments that still say "note gate", such as `internal/orchengine/watcher.go:7`, were left on purpose, as the review's fix says.

Tool calls:
1. A grep for "note" or "notes" over the orch and beam packages, the role files and the orch stencils. My context only had a search for the multi-word phrases.
2. A grep for other mentions of the note gate. My context did not show where else the replaced phrase appears.

I created no throwaway repositories.
