```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function, branch and error path the diff adds or changes, run one concrete case through the code.

**Cases run:**

- **`PushOwedTagsForTest`** (`internal/fabricengine/export_test.go:717-721`). Ran it with the row's fixture. It builds a fresh `Mutations` and calls `pushOwedTagsByRule` with a nil sleep. The rule's `runRule` call already passes a nil lock, so "with no lock taken" holds. No push runs in the row, so the nil sleep is never reached. When no owed tag exists or every push succeeds, it returns nil, which fits "the error that stopped the pushes". Correct.
- **Row `AnUnreachableOriginFailsTheOwedTagPushWithItsTransportError`** (`remoteteardown_integration_test.go:258-271`). Correct; each step:
  1. **Fixture.** It has the job kind remove, `DeleteTaskOnOrigin` false and `WeftTip = f.tip`, the sibling commit. The planted tag is `archive/<slug>/<weftRoot HEAD>`. HEAD is the records prime's commit, not `f.tip`, so the tag is not the job's own tag.
  2. **First rule answer.** `OwedTagPushes` asks for `PhaseUnderLock` and `FieldLocalRefs`. `readLocalSides` resolves `recordsRoot`. In `readLocalSide`, `RemoteURL(origin)` succeeds, because `mustBreakOrigin` only changes the URL. `LocalTags` then holds the planted tag.
  3. **Owed tag found.** `owedStores` returns the records store alone (teardownchild.go:96). `owedTags` keeps the planted tag, since it is not the job's own tag (teardownchild.go:123-124). `OriginTagsRead` is false, so the rule asks for `PhaseOrigin` and `FieldArchiveTags`.
  4. **Origin read fails.** `readOriginTags` → `TagsToList` returns records, true. `remoteTagsUnder` → `archiveTagNamespaceAt` reads the cached config answer for a fresh hub path, with no network. `ls-remote origin` then runs against the missing path and fails with a `*GitError` whose args are `ls-remote`. That error is wrapped with `%w` at remoteteardown.go:270, stored in `r.readErr` at :216, and returned as a `*fieldReadError`.
  5. **Failure recorded, not returned.** `recordTransportFailures` sees one part whose class is transport failure: `IsTransportFailure` counts a gone repository path (transport.go:100). It records a `ReadFailure` with `Field = FieldArchiveTags`. `runRule` re-asks the rule, `teardownStopped` is true, the answer is empty, and `runRule` returns the snapshot with a nil error (executor.go:126-129, 160).
  6. **Return path taken.** In `pushOwedTagsByRule`, `err` is nil and `run.failed` is nil. The `ReadFailures` loop matches `FieldArchiveTags` and returns `fmt.Errorf("%w: %w", ErrArchiveFailed, run.readErr)` (remoteteardown.go:137-140).
  7. **Assertions.** `errors.Is(err, ErrArchiveFailed)` is true. `IsTransportFailure(err)` is true: `errors.As` finds the `*GitError` through two `%w` layers. If this path dropped `run.readErr` from the chain (`%v`, or `ErrArchiveFailed` alone), `errors.As` would fail and the second assertion would fail. So the row pins the path it runs.
  8. **No leak between rows.** `namespaceAnswers` is a process-wide cache keyed by store path. Each row builds its own hub through `CopyHub`, so no answer carries over.
- **Doc comment of `TestRemove_UnreachableOriginFailsClosed`** (`remove_archive_integration_test.go:36-37`). Checked it against `Remove` → the `Removal` rule (removal.go:222, 237-249). The local tag action comes before both worktree removals and the local task-branch delete. The teardown-child seam then fails on the broken origin with `ErrArchiveFailed`. "Remove errors, removes both worktrees and keeps the weft tip under its local archive tag" matches that flow, and matches the test body's three assertions at lines 52, 56-63 and 64. Correct.
- **Added sentence in the doc comment of `TestRunTeardownChild_RunsTheRemoteStepsInOrderUnderTheLock`** (line 115). It matches what the new row runs. Correct.

**Findings:** none.

Tool calls:
1. Read `TagsToList`, `owedStores` and `remoteTagsUnder` (teardownchild.go, remoteleftover.go) and `runRule`'s phase and action branch (executor.go:119-172). My context lacked the store selection, the `ls-remote` call and what `runRule` does after it records a transport failure.
2. Read `archiveTagNamespaceAt` and found `namespaceAnswers` / `originNamespaceAt` (archive.go:82-105, recordslayout.go). I needed to confirm the namespace lookup before `ls-remote` makes no network call and cannot fail first by another route.
