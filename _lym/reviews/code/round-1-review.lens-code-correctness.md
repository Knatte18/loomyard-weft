```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the functions and branches the diff changes.

Per function or branch, the case I ran and the result:

- `internal/creelengine/slackpost.go` `openingSlug`, new `{"released"}` phrase:
  - Case `[operator] released fix-login: bundles B1, B2`: `rest` is `["released","fix-login:",...]`. The phrase list is walked in order: `severe halt` doesn't match, `held` doesn't, `released` matches with `len(rest)=4 &gt; 1`. The trailing colon is trimmed and it returns `fix-login`. Correct.
  - Boundary `[operator] released` with no slug: `len(rest)=1`, which is not `&gt; 1`, so no phrase matches and it returns `""`. Correct.
  - Shadowing: the phrases compare whole words. `released` is one word and no other phrase starts with it or is a prefix of it, so `held`, `merge ready` and the others cannot shadow it or be shadowed by it. Correct.
  - Empty body: `words` is empty and it returns `""`, as before. Correct.
- `internal/dobbyengine/triage.go` `triageLine`, new wording:
  - Case of one note, fresh and due: it returns `[dobby triage] bug notes to bundle into darn tasks and release yourself, then report: B2 \`new-bug\` (board) 1d old new due`. The prefix is unchanged, so `postsWith(triageLinePrefix)` and the orch's rule on the `[dobby triage]` opening still match. Correct.
  - Empty `listed`: it would return the prefix and the phrase with no items. `postTriage` cannot reach that, because it posts only when `fresh` or `due` is non-empty, and both come from `listed`. Behaviour is unchanged. Correct.
  - Event path: `eventText` (`internal/dobbyengine/events.go:28`) cuts at the first `] ` and keeps the rest whole without truncating, so the longer text is recorded in full. Correct.
  - Failure path: the failure handling for `Post` and `UpdateState` is untouched, so no state is left inconsistent by this change. Correct.
- `internal/darnengine/spec_test.go`, new `measureOneHost` constant in the two rows: it is a plain substring check, run the same way as `measureNoSubagent`. Correct.
- `internal/creelengine/slackpost_test.go`, new `Released` row: the expected `fix-login` is a literal, not derived from the code. Correct.

Findings: none.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `func eventText` in `internal/dobbyengine`: to confirm the longer triage line is not truncated when it is recorded as an event. The manifest did not include `eventText`'s body.
