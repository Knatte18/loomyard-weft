```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each thing the diff changes, find what depends on it and check that it still holds.

**List: change → set found → covered or not**

1. **`fixerOutcome.note()` text and `earlierReplyLine`**
   - Its only caller is `fixAndRerun` (`detachfixer.go:288`). `TestRunWithFixer` asserts the marked reply, and `gatecli/doc.go` is updated.
   - `gatefixer/rowgate.go:348` calls a different `note()` on its own type. Its tests are unaffected.
   - The only stencil naming `## Cold fixer reply` is Webster's in the `_bolt` copy. This tree's `contracts/stencils` holds no such fragment.
   - Covered.
2. **`cardFixerKit.format` and `settledTree`**
   - The constructors are `newCardFixer` and the test rig, both updated.
   - The callers are `fixAndRerun`, whose docstring is updated, and `settleLiveFixer`, whose docstring is not. See finding 2.
3. **Meaning of `gate.format`**
   - `template.yaml` and the `Config.Format` comment are updated.
   - `docs/languages.md`, `internal/gateslot/doc.go` and `docs/overview.md` are not. See finding 1.
4. **Files rewritten after a red gate**
   - `gatecli/doc.go` is updated.
   - `docs/languages.md` states the opposite. See finding 1.
5. **The "Format the changed source files" commit from a second maker**
   - `sourceformat.CommitRewrite` allows other callers.
   - The comment on `CommitMessage` still names one maker. See finding 3.
   - My search of `weaverengine`, `runplan`, `weavercli`, `loomshed` and `planparser` showed no code that rejects this subject.
6. **`execution.uncommitted` and `leavesTestCounts`**
   - It is set in `runTest` and read in `testcounts.go`.
   - `budgetdoc.go`, `PATTERN-test-speed.md` and the budget test are updated.
   - Covered.
7. **`TestCountNoticeLine`**
   - It opens with `gate test: budget notice:`. The readers match `gate test: budget finding: ` and `budget findings: `, so none takes it for a finding.
   - `gateslot/doc.go` is updated.
   - Covered.
8. **Rule documents, stencils and commits**
   - The test-count section of `PATTERN-test-speed.md` is updated.
   - No PATTERN change is declared, and the diff changes no stencil.
   - Each of the three commits carries a `Root-Cause:` trailer, and none needs a `Pattern-Departure:`.
   - Covered.

**Findings**

1. **LOW, consistency: `docs/languages.md:87-91`, with `internal/gateslot/doc.go:177-179` and `docs/overview.md:494`**
   - Summary: the documents that define `gate.format` and the formatting still describe only the row-end step.
   - `docs/languages.md` says "A failed gate leaves the files as the agent wrote them, so the agent that fixes the failure need not read them again."
     This is now false for a card gate. After its cold fixer, `formatFixerEdits` rewrites the implementer's uncommitted files, and the re-run can still fail and hand them back.
   - The same passage says `gate.format: false` turns "the step" off. `gateslot/doc.go` says "false turns a run's format step off", and `overview.md` says the same. None says the key also governs the fixer's files, as `template.yaml` and `config.go` now do.
   - Fix: add the card fixer case to `languages.md` and limit the "failed gate" sentence. Extend the `gate.format` lines in `gateslot/doc.go` and `overview.md`.
   - Evidence: `docs/languages.md:84-92`, `internal/gateslot/doc.go:177-179`, `docs/overview.md:494`, `internal/gatecli/fixerformat.go:41-64`, `internal/gateslot/template.yaml:9`.

2. **LOW, consistency: `internal/gatecli/detachfixer.go:170-177`**
   - Summary: `settleLiveFixer` now formats files and may make a commit, but its docstring says neither.
   - The package doc describes formatting only for the red-verdict path: "It then runs the gate again".
   - Fix: add one sentence to the docstring, and one to the `# Card fixer` section of `gatecli/doc.go`, saying that a live fixer's files are formatted before the gate runs.
   - Evidence: `detachfixer.go:170-176` and `:202`, against `:232`, where `fixAndRerun` has the sentence. Also `internal/gatecli/doc.go:842-847`.

3. **NIT, consistency: `internal/sourceformat/step.go:19`**
   - Summary: the comment "CommitMessage is the message of the commit the format step makes" is stale, since `formatFixerEdits` commits under it too.
   - Fix: reword it to "the message of a commit that holds only formatting".
   - Evidence: `internal/sourceformat/step.go:19-20`, `internal/gatecli/fixerformat.go:59`.

**Tool calls**
1. Searched docs, contracts, `pattern/`, plugins and code for `gate.format`, the commit message, the notice and the test-count terms. My context held only the Go callers.
2. Tried to read the Webster card-fixer fragment in this tree, which does not exist. Also searched the contracts and docs for cold fixer wording, and the `gateslot` docs for format lines. My context had only the `_bolt` copy.
3. Read `docs/languages.md:78-96`, `gateslot/doc.go:172-182`, the rest of `sourceformat`'s package doc and the fixer commit-subject fragment. The first search pointed to them.
4. Searched for code that reads commit subjects. My context did not show whether a new commit subject inside a batch breaks a reader.

I created no throwaway repository.
