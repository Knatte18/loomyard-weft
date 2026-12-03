```yaml
lens: code-scope
outcome: reported
```

code-scope lens: trace each change in the diff to a goal point of the decision record. The record has no `Added after Discussion` entries.

**Per change, the decision it traces to**

1. Comment cuts across the production files of `internal/fabricengine` (comment and blank lines only; end-of-line field comments moved above their fields; colon-to-period rewrites such as `anchorstop.go:1`). Traces to D6 (comments cut to contract and reason, rule detail removed).
2. Commit `761bfa1aa`, which re-breaks the engine's new comment lines at sentence and clause boundaries. Traces to D6, since it formats the text D6 writes.
3. `internal/fabricengine/doc.go` rewritten from 804 to 99 lines: the intro, the executor loop, the reader and the git note, the runner registry, guards, locks, the mutation record and seams.
   - The reader, runner registry, guards, locks and seams sections trace to D6.
   - The mutation record section is forced by a traced change. `cmd/lym/destructiveguard_test.go:251` has a `//testtiming:keep` marker that names doc.go as naming the guard test, and its error messages at :268/:292/:316 cite "the mutation record section of fabricengine's package doc".
   - The `# The executor loop` section (doc.go:12–26) traces to no listed topic, and nothing outside doc.go points at it (see the finding below).
4. `PATTERN.md` lines for PATTERN-fabric-core and PATTERN-gitrepo-client-boundary. Trace to D10; both match the declared text word for word (`001-root.diff:10,13`).
5. `pattern/PATTERN-fabric-core.md`: the opening line; the once-a-phase read bullet (D2); the one-runner-per-kind bullet (D3); the Tests section rewritten to broad flow tests only (D7); the deleted "A test whose rule a core row covers is deleted" bullet; the deleted test-import bullet. All trace to D10 (`037-pattern.diff:8-55`).
6. `pattern/PATTERN-gitrepo-client-boundary.md`: the opening line and the "Fabric parses no git output" bullet. Traces to D10 (D4) (`037-pattern.diff:65-75`).
7. `pattern/PATTERN-lym-files.md`, where a pointer to removed package-doc text is deleted. Forced by change 3 (`037-pattern.diff:87`).
8. `docs/overview.md:624`, where "see the `internal/fabricengine` package documentation for rationale" is dropped. Forced by change 3 (`002-docs.diff:9-10`).

**Per decision, the changes that build it**

- D6, engine comments cut to contract and reason with rule detail removed: changes 1 and 2.
- D6, `doc.go` documents only the reader, the runner registry, the guard and lock placement and the seams: change 3, with the excess noted below.
- D10, PATTERN-fabric-core line and background take D2, D3 and D7; drop the test-import clause and the core-row-covered rule; Tests section rewritten to D7: changes 4 and 5.
- D10, PATTERN-gitrepo-client-boundary line and background take D4: changes 4 and 6.
- Added after Discussion entries: none in the record.

No decision goes unbuilt.

**Findings**

- **LOW, class `scope`.** `internal/fabricengine/doc.go:12-26` (`# The executor loop`). D6 limits doc.go to "the reader, the runner registry, the guard and lock placement, and the seams" (`_lym/discussion/decision-record.md:22`). The rewrite adds an executor-loop section on `runRule`'s phase, action and stale-reread cycle and on lock release order. No test, doc or comment outside doc.go cites that section (a grep for "executor loop" hits only `doc.go:12`). The mutation record section, by contrast, is forced by `cmd/lym/destructiveguard_test.go:251,268,292,316`. The fix is to fold what the executor loop needs into the reader and locks sections, or drop it. The loop's stale-reread clause already repeats the reader section (doc.go:19 vs doc.go:31–32), and its lock-release sentence belongs under `# Locks`.

No throwaway repository created.

Tool calls:
1. `git diff --name-only` filtered to non-Go and test files in fabricengine, plus a grep of the record for "Added after Discussion": to confirm every hunk is a Go comment change or a listed doc/PATTERN file, and that the record has no amendments. The manifest had only the diffstat tail.
2. A grep for "executor loop" across cmd, internal, pattern, docs, PATTERN.md and contracts: to check whether any reference forces the doc.go executor-loop section the way the guard test forces the mutation record section.
