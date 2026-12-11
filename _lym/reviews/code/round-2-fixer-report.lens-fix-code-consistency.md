```yaml
lens: fix-code-consistency
outcome: reported
```

Lens: fix-code-consistency, checking the F1 change at `internal/boardengine/doc.go:319-320`.

Sets I left unchecked: none. F1 is a one-paragraph doc fix, and I reran its search across `internal/boardengine/doc.go`, `internal/boardengine/raddlefile.go` and `internal/loomshed/doc.go`.

no findings

- The new sentence matches the code. The replay save at `internal/boardengine/replay.go:615` calls `store.Save` directly and never reaches `releaseUnparkedRaddleParts`.
- It matches the paragraph's sibling sentences on scope changes at `doc.go:54` and `doc.go:58`, which use the same "the replay merges it as a field" wording. The new text keeps that wording and adds the release clause.
- Two twins don't mention the replay: the `FileRaddle` doc at `raddlefile.go:106-110` and `internal/loomshed/doc.go:193-195`. Both say that the write lifting a park releases the part. The ruling and the review's fix leave them unchanged on purpose, and the fix did not make them wrong, so the rubric doesn't count this as a finding.
- "cross-machine replay" appears nowhere else in `doc.go`, where other sentences say "the replay" or "a rejected push's replay". A reader still understands it, so I don't raise it.

Tool calls:
1. grep for `replay` and `cross-machine` in `doc.go`, `raddlefile.go` and `internal/loomshed/doc.go`, plus `replay.go:600-620`. My context had only the grep line for the save site, not the code around it or the doc's other replay sentences.
2. grep for park release and lift wording in `internal/loomshed/doc.go` and `raddlefile.go`. My context did not hold those sibling doc comments.

I created no throwaway repositories.
