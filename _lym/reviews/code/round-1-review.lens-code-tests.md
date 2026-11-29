```yaml
lens: code-tests
outcome: reported
```

Task: for the code-tests lens, find the test row that pins each behaviour this diff adds or changes.

**Per-behaviour list**

1. A terminal batch with a digest gets three indented lines under its status line (`render.go:579-582`, `progressDigestLines`). Pinned by the row "progress lists a terminal batch's deviations, departures and renames from its digest" (`template_test.go:1198`), batch 01.
2. An empty list reads `none` (`joinedOrNone`). Pinned by the same row, batch 02 with `Digest: &websterengine.Digest{}` (`template_test.go:1206`, `1213-1215`).
3. A rename renders as `old -> new (reason)`, and several renames join with `; `. Pinned by the same row, two renames (`template_test.go:1201-1204`, `1211`).
4. Deviations join with `, ` and departures with `; `. Pinned by the same row, two items in each list (`template_test.go:1209-1210`).
5. A terminal batch with no digest keeps its bare status line. Pinned by "progress lists terminal batches only, omitting in-flight and unrecorded ones" (`template_test.go:1182`), "progress follows slice order" (`template_test.go:1187`) and "progress skips a nil batch record" (`template_test.go:1194`, expecting `02-webster-foundation: done`). These rows would fail if digest lines appeared for a nil digest.
6. The old inline `(pattern departures: …)` suffix is gone. Pinned by the replaced row's exact-equality literal (`template_test.go:1198-1215`).
7. The renderer does not branch on status, so a terminal batch that is not `done` but has a digest also gets the lines. No row uses a `failed`, `stuck` or `dead` digest. There is no branch to cover, so this is not a test-gap finding; whether the behaviour is right belongs to code-correctness.
8. The stencil wording in `webster-template-master.md:70-71` and `355` is static prose and exempt.

No test or fixture outside `template_test.go` asserts the old or new progress format.

**Findings**

None. Every behaviour the diff adds has a row that would fail if it broke. The row's expected value is a literal, so it is not tautological. It replaces the old departures-only row and duplicates no other row's coverage.

Tool calls:
1. A grep of the repository for the old and new progress strings and for `RenderProgress(` callers in tests. My context had only the narrower `.go`/`.md` grep, and lacked the other `RenderProgress` rows that pin the no-digest case.
