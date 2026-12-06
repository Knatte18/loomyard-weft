```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: find the test behind each critical behaviour the diff adds or fixes, and flag narrow tests the diff adds.

**Per critical behaviour, the test that pins it:**
- `docs/overview.md` area paragraph (F5 and F6 sentences): this is prose only and adds no behaviour, so it needs no test. Static prose is exempt.
- `internal/areaengine/doc.go` package doc (prime-session reason): a comment only, with no behaviour, so it needs no test.
- `internal/areaengine/session.go` `NarrowsToPair` doc comment (prime-session reason): a comment only. The function body is the same at the review base and at HEAD, so it needs no test.

The diff adds and changes no test files. It covers 3 files with 8 insertions and 4 deletions, all in prose or comments. So it adds no narrow tests and loosens no assertions.

**Findings:** none.

Tool calls: none. The diff pieces and the `git diff --stat` already in my context answered every question this lens asks.
