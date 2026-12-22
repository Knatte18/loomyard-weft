```yaml
lens: fix-code-consistency
outcome: reported
```

Task: a fix-code-consistency check of the change set against its surroundings and the sets it had to cover.

Sets left unchecked: none of F1, F3, F4, F8, F9 and F10. F2, F5 and F6 are not set-shaped. For F7 I compared only against the earlier diff already in context, with no new search.

no findings

The F4 twin in `internal/boardengine/doc.go:23-24` already states the `user`-note exception, so it agrees with the new `set-deps` help.

Tool calls, none of them covered by my context:
1. Grep for other statements of waits on a note (F4 twins).
2. Grep for other descriptions of the entry-types spec (F9).
3. Grep for other mentions of the built-in types and the notes topic (F10, F9).
4. Grep for the verbs taking a slug and for handle claims (F3).
5. Grep for texts that rely on the overlap rule (F1, F8).
6. Read `internal/boardengine/doc.go` around the note-wait sentence, since call 1 showed only its first line.

I created no throwaway repositories.
