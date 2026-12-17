```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the affected-set lens: what the diff's changes force outside the lines it touches. Only one member of the set is left wrong, the gitshim package doc. The log outcome change below it is minor.

**Per change, the set found:**

1. **`openHostGitAt` gains `checkStart`.**
   - Callers: `OpenHostGit` (true) and `OpenHostRecordsGit` (true), both updated in the diff. `OpenHostGitFor` is new.
   - `OpenHostGit`'s users keep the check: `hostmerge.go:121`, `webstercli/reset.go:129`, `broadhostgitrequest_linux_test.go:83` and `broadhostgit_linux_test.go:84,126,183`.
   - The doc comments of `OpenHostGit` and `OpenHostRecordsGit` still say a missing or unapproved policy is refused with nothing changed, which still holds.
   - Covered.
2. **The policy refusal moves from open to the first confined run for a stage or a commit.**
   - `PATTERN-tent-git-writes.md:98` says "While that policy is missing or not approved, each operation refuses with nothing changed, naming the copy and `lym tenter approve`." That still holds: a missing policy is refused in `ForHostGit` at `tenting/hostgit.go:84-86`, and an unapproved one in `asRefusal` on exit status 125. Its "Held by" test still exists and was extended.
   - The broker package doc (`internal/strandbroker/doc.go:71-82`) describes open, then read, then Decide, and is not made wrong.
   - The fabricengine package doc is updated in the diff.
   - The gitshim's `forwardOperations` (`run.go:287-297`) prints `answer.Stderr` and returns exit 1. That matches the old broker-error path (`exitFailed = 1`), without its `git: ` prefix.
   - The broker's served-log line (`handler.go:63, 205-212`) is a reader of this outcome; finding 2.
   - Covered except finding 2.
3. **`commitTree` is split out of `HostGit.Commit`, and `runHostCommit` calls it with the tree it already wrote.**
   - The other caller of `Commit` is `hostmerge.go:468`; its signature and behaviour are unchanged.
   - The tests at `broadhostgit_linux_test.go:273,281,297` still drive `Commit`.
   - Covered.
4. **The broker's `gitFacts` opens with `OpenHostGitFor`.**
   - The broker doc's open-then-read order is unchanged, and the records kinds still use `OpenHostRecordsGit`.
   - Covered.
5. **Package-doc timing figures (`internal/gitshim/doc.go`, `internal/fabricengine/doc.go`) and the commit message.**
   - Neither commit carries a trailer.
   - No PATTERN changes are declared, and the diff makes none.
   - No stencil is touched.
   - Not covered: finding 1.

**Findings:**

1. **MEDIUM, consistency.** `internal/gitshim/doc.go:25` says "the host's part of such a commit fell from 394 ms to 140 ms". It sits right after line 24's 201 ms for the whole brokered commit, so the host's part reads as larger than the whole.
   - The doc does not name the different setup that `_lym/landing/summary.md:51` admits ("came from a different setup, so it does not compare").
   - Evidence: `internal/gitshim/doc.go:22-26`, `_lym/landing/summary.md:43-51`.
   - Fix: name the setup difference in the doc, or drop one of the two figures.
2. **LOW, consistency.** For a commit refused by an unapproved policy, the served-log outcome changes. The broker log used to record the refusal text, because it came as a `gitFacts` error that `servedOutcome` logs. It now records only exit status `1`, because the refusal comes back in a `GitAnswer`. The policy reason no longer reaches the daemon's Warn line.
   - Evidence: `internal/strandbroker/handler.go:63, 97-99, 205-212, 228-237`; `internal/fabricengine/hostgitrequest.go:475-477`.

Tool calls:
1. grep for docs and code describing the open-time policy check and other `OpenHostGit` users: the manifest held no repo-wide search for doc readers of that behaviour.
2. grep in the `PATTERN-tent-git-writes`, `PATTERN-strand-broker` and `PATTERN-gitrepo-client-boundary` backgrounds and the broker and gitshim docs: the manifest held no `pattern/` file.
3. Read `PATTERN-tent-git-writes.md` lines 86-110 and searched the docs for start-count claims: I needed the exact rule text about refusal under the policy.
4. grep in `strandbroker/doc.go` and `fabricengine/doc.go`: their descriptions of the open and read order were not in context.

I created no throwaway repository.
