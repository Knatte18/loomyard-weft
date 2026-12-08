```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything outside the changed lines that the diff's changes force: callers, readers, tests, docs, specs, PATTERN entries and commit trailers.

**Per change, the affected set:**

- **Multi-line entry layout** (`labeledParagraph`; multi-line text now goes below `Decision:` / `Rationale:` after a blank line). Covered.
  - Readers in `internal/discussionparser` work by heading and fence, never by label, so the new layout changes nothing for them:
    - `ParseAddedDecisions`, `AddedDecisionTexts` and `DroppedCreates` (`append.go:208-298`).
    - `addedDecisionSpans` and `IdentityText` (`identity.go:76-112`).
    - `CheckAddedEntriesSubset` (`replacecheck.go:177`).
    - `SplicePart` / `listedDecisions` (`partsplice.go:108-188`).
  - Other readers:
    - `driftengine/judgesnapshot.go:380` compares entry text verbatim.
    - `loomshed/darnwrite.go` only mentions entries in prose.
    - `loomcli/decision.go:482,488` builds mail from `d.Decision` and never reads the record.
  - No Go code parses a `Decision: ` prefix, and no spec, stencil or `pattern/` doc describes the label layout.
  - Test fixtures that build entries by hand all use one-line texts, which keep the old layout:
    - `loomshed/gates_test.go:315`
    - `websterengine/template_test.go:897`
    - `recheckbatch_test.go:110`
    - `recordbatch_test.go:1771`
    - `discussionparser/append_test.go:31`
  - `AppendDecisions`' doc comment and `doc.go` are updated.
- **Open-fence refusal** (`fenceLeftOpen` plus the new error in `insertDecision`). Partly covered.
  - The one caller is `loomcli/decision.go:1827` (`deps.append`), and its error reaches the user through the `err != nil` branch at `decision.go:1214-1215` with `decisionWayRetry`.
  - No test asserts that refusal outside `discussionparser`.
  - That leaves the way-forward clause stale; see the finding below.
- **`fencedLines` reuse.** No signature changed, so nothing else is affected.
- **Test rename** (`TestAppendDecision_EmptyFieldWritesNothing` → `TestAppendDecision_RefusedFieldWritesNothing`). Grep finds no other reference to the old name.
- **Commit messages and departures.** Covered.
  - Commit `67b8e1090` has a `Root-Cause:` trailer, and it names the defect the diff removes.
  - The range has no `Pattern-Departure:` or `Loosened-Check:` trailer.
  - The directive declares no PATTERN changes.

**Findings**

1. **LOW, consistency.** Location: `internal/loomcli/decision.go:1214-1215` (the `decisionWayRetry` constant is at `decision.go:85`).
   - The new open-fence error reaches `lym loom decision add` as `…; close the fence; way forward: re-run "lym loom decision add"; nothing is appended`.
   - The trailing `way forward:` clause says only to re-run the verb, and a re-run with the same text is refused again.
   - The actual fix, "close the fence", sits in the message body instead of the clause `PATTERN-refusal-way-forward` requires (`pattern/PATTERN-refusal-way-forward.md`, first bullet).
   - Fix: give the fence refusal its own way forward. Either export a sentinel from `discussionparser` and map it in the `decision.go` switch, as is done for `ErrNoDecisionsHeading`, or put the clause in the error text itself.

I created no throwaway repositories.

Tool calls:
1. Grepped contracts, plugins, docs, pattern and Go tests for `Decision: ` / `Rationale: `, because my context held no spec, stencil or test fixture that names the label layout.
2. Grepped Go tests for multi-line decision or rationale fixtures, to find tests that assert the old multi-line layout.
3. Grepped specs and Go for a described `Decision: &lt;…&gt;` label format, to confirm no rule document describes the layout.
