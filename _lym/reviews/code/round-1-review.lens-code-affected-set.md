```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff I traced what calls, reads, asserts or describes it, and flagged what the diff leaves wrong.

**Per change, the set found:**

- **`hubforge` template copy writes in process instead of force-pushing** (`template.go`, `doc.go`, `template_test.go`)
  - Callers: `copyTemplate`. Covered.
  - Assertion: `assertBindingFoldedAndPushed`, which now also checks the reflog subject. Covered.
  - Docs: `internal/hubforge/doc.go` and the `template.go` header are updated. Covered.
  - The `docs/research` preambles and index entries are updated. Covered.
  - `pattern/PATTERN-test-isolation.md:278` still says the copy force-pushes. **Not covered (F1).**
  - `docs/research/speed/fabric-test-speed-survey-2026-11-03.md:291` cites the amend and force-push, but it is a measurement report and exempt. Covered.
- **`MergeHeadPresent` reads the MERGE_HEAD file**
  - Callers: `websterengine/gitwrap.go:64,863` and `fabricengine` `mergestate.go`, `mergestateactive.go`, `mergelifecycle.go`. They are unaffected because the answer is the same.
  - Pinned list: its removal from `cmd/lym/gitrepoboundary_test.go` is consistent now that it runs no git.
  - Tests: `merge_integration_test.go:168-245` still asserts it. Covered.
- **`StageAndCommit` commits first**
  - Callers in `fabricengine` and `sourceformat` see the same return contract. Covered.
  - Its new doc comment contradicts the repository-programs rule in `pattern/PATTERN-gitrepo-client-boundary.md`. **Not covered (F2).**
- **`ConfigEntries` reads in process**
  - Caller: `fabricengine/recordslayout.go:81`. Its pattern is lower-cased with `strings.ToLower`, but `remote.origin.push` is not, so an upper-case `originRemoteName` would send it to git. That only falls back to git, so it is correct.
  - The `refscan.go` header, the gitrepo `doc.go` and the PATTERN background are updated. Covered.
  - `gitreads_integration_test` gains a subsection row. Covered.
- **`gitexec.RepositoryConfig` added**
  - Documented in `gitexec/doc.go`.
  - The freeze exceptions in the PATTERN background already count a config listing. Covered.
- **`Fetch` runs one fetch where one fetch does**
  - The failed-command text becomes `fetch --prune origin`. No test asserts the old text: a grep of the gitrepo tests for the "own diagnosis" text found nothing.
  - `gitrepo/doc.go` and the `pull.go` header are updated. Covered.
- **`HasUnpushed`, `HasUnpulled`, `IsAncestor`, `CommitsNotIn`, `FirstParentsNotIn` answer in process**
  - Callers in `fabricengine` (`pull.go`, `pushclassified.go`, `replay.go` and others) keep the same contract.
  - Doc comments and gitrepo `doc.go` are updated. Covered.
- **`fabricengine` names the auto-gc settings `autoGCOffSettings`**
  - The same settings list stays as a literal in `fabricengine/seedlocalbares.go:65`. **Not covered (F3).**
- **`cmd/lym/main_integration_test.go` pusher cleanup**
  - Self-contained, with its comment updated. Covered.
- **Commit messages and departures**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is in the range, and none is needed for these edits.

**Findings:**

- **F1**: MEDIUM, class consistency.
  - Location: `pattern/PATTERN-test-isolation.md:278`.
  - Summary: the background still says "a copy force-pushes its folded board commit to that ref". The copy now writes the commit into the bare in process (`internal/hubforge/template.go` `foldRelocatedBinding`/`publishAmendedHead`, and `internal/hubforge/doc.go:631`, "a copy writes its folded board commit to that ref in origin"). The diff updated the hubforge docs but left this rule document stale.
- **F2**: LOW, class consistency.
  - Location: `internal/gitrepo/gitrepo.go:230-231`.
  - Summary: the doc comment says "so a pre-commit hook of the repository runs even when nothing is staged". `pattern/PATTERN-gitrepo-client-boundary.md` (Repository programs) states that a hook in the repository's own hooks directory never runs under lym's git, because every child takes lym's `core.hooksPath`, which holds only fabric's post-checkout hook. The change description itself notes the git layer's hooks directory holds none.
  - Fix: drop the clause, or restate it as a hook in the hooks directory the call runs with.
- **F3**: LOW, class consistency.
  - Location: `internal/fabricengine/housekeeping.go:109` and `internal/fabricengine/seedlocalbares.go:65`.
  - Summary: the diff introduces the named `autoGCOffSettings` for the gc-off key/value pairs. `initQuietBare` still repeats the same literal `{{"gc.auto", "0"}, {"maintenance.auto", "false"}}`, so the two lists can drift apart (PATTERN-code-conventions: a name that can go stale is one named constant).

I created no throwaway repositories.

Tool calls:
1. Grepped tests for the fetch failed-command text, docs and pattern files for the old force-push wording, and read `recordslayout.go:70-90` for the `ConfigEntries` caller's pattern. My context held none of these.
2. Read `PATTERN-test-isolation.md:270-282` to confirm the stale line, grepped gitrepo tests for the diagnosis text, and grepped for `MergeHeadPresent` readers outside the callers I already had.
