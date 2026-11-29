```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if the behaviour broke.

**Per behaviour, the test that pins it**

1. **`ParseVerifyRun` keeps `--- FAIL:` headers across another package's `ok` and `?` lines.** Pinned by the new `TestParseVerifyFailures` row "another package's ok line between a failing test and its package's FAIL line keeps the test" (`internal/websterengine/verifyparse_test.go:85-95`). The base code clears the block at `ok`, which would make the row yield `pkg/a` as a package identity. The row would fail.
2. **The `summarized` flag survives an `ok` line.** Pinned by the same row: its bare `FAIL` sits between `?` and `ok  \tpkg/d`. If the flag were reset on `ok`, the row would gain a `pkg/a` package identity and fail.
3. **The `crashed` flag survives an `ok` line.** No row pins it. No row has a failing test, then a column-0 `panic:`, then another package's `ok`, then the package's `FAIL` line. The existing "timeout is a package identity" row puts the `ok` line before the panic, and has no test header.
4. **`blockStart` still moves on `ok` lines, so a package identity's tail leaves out other packages' earlier lines.** Pinned by "timeout is a package identity" (`verifyparse_test.go:97-101`): its tail leaves out `ok  \tpkg/b`.
5. **Interleaving in the shape `lym gate test` writes.** In that shape the subtest header is indented and comes before its parent's column-0 header, and the failure message sits above the header (`internal/gatecli/counters_test.go:208-212`). No row pins it. The new row uses plain `go test` order instead: the parent header at column 0 first, then the subtest indented under it, with its message nested below.
6. **The failed-batch fixture makes `failBatch` ask git nothing.** No test pins it.
   - The new `PaneCwd`/`WorktreeRoot` make `TrackedRel` return early (`internal/runplan/suspect.go:287-288`), before `git.IgnoredPath`, so the claim in the fixture's comment holds.
   - But the fixture leaves `Git` nil (`batchfail.go:87-89`: nil means the real repository). Run in a checkout, `TestFailBatch` passes whether or not git is reached. A regression shows only in a tree with no `.git`.
7. **`TestFailBatch_RecordsSuspectBlobs` still records blobs.** It still checks what it says: it overrides both fields with the scratch repo (`batchfail_integration_test.go:53-54`, `73-74`). Covered.

**Findings**

- **MEDIUM**, `design` — `internal/websterengine/verifyparse_test.go:85`
  - **Summary:** the new interleaving row does not reproduce the header order and indentation the gate log uses. So nothing pins what the parser reports for the log the Goal quotes.
  - **Effect:** in the gate's shape, `addHeader` drops the indented subtest because its parent is not yet recorded (`internal/runplan/verifyparse.go:150`). The parser then names only the parent test, with an empty tail.
  - **Evidence:** `internal/gatecli/counters_test.go:208-212`; `internal/runplan/verifyparse.go:147-153`.
- **LOW**, `design` — `internal/websterengine/verifyparse_test.go:85`
  - **Summary:** no row pins that a failing package's `crashed` flag survives another package's `ok` line. A change that reset only `crashed` on `ok` would pass every row and drop the package identity of a package that crashed after a failing test.
  - **Evidence:** `internal/runplan/verifyparse.go:96-97`, `107`, `112-115`; the rows at `verifyparse_test.go:76-101`.
- **LOW**, `design` — `internal/websterengine/batchfail_helper_test.go:31-41`
  - **Summary:** the fix's goal that the tier0 `TestFailBatch` asks git nothing has no test that fails when it breaks. The fixture leaves `Git` nil, which means real git, so a regression passes in any checkout with `.git`.
  - **Fix:** a `Git` stand-in in the fixture that fails the test on any call would pin it.
  - **Evidence:** `internal/websterengine/batchfail.go:87-89`, `100`; `internal/runplan/suspect.go:287-290`.

**Tool calls**

1. `grep` of `func SuspectBlobs` in `internal/runplan`: my context did not have the suspect-blob path `failBatch` calls, needed to settle whether the fixture keeps git out.
2. `grep` of `func TrackedRel` in `internal/runplan/suspect.go`: needed to confirm the early return before `git.IgnoredPath` when the path lies outside the worktree root.
