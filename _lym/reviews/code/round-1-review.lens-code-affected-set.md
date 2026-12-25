```yaml
lens: code-affected-set
outcome: reported
```

Task: apply the code-affected-set lens to the committed diff and find what it leaves stale outside the lines it touches.

**Affected set, per change**

1. **`terminalGateStop` keeps everything ahead of `\n\nFull log: `; the signature is unchanged.**
   - Only caller: `haltOnTerminalGate` (`burlerfix.go:562`). Covered.
   - Writers of the separator: `internal/loomshed/verifygate.go:397` and `internal/loomshed/redfirstgate.go:289`. Both write exactly `\n\nFull log: %s\n`. Covered.
   - Writer of the leading note: `internal/verifytree/parentmerge.go:46`, with its sibling notes for a failed merge, a refused merge and an unchanged tree. All end in `\n\n` ahead of the findings. Covered.
   - Terminal text with no log line: `unchangeableFindings` in `internal/driftengine/check.go:476`. It joins its parts with single newlines, so it is one paragraph in the parts I read, and it still comes through on one line. Covered.
   - `strings.TrimSpace` in `checkGates` (`internal/burlerengine/fix.go`) trims only the ends of the text. The separator survives. Covered.

2. **The halt reason (`OutputPointer.Reason`) is longer.**
   - My search found no code that parses this reason or limits its length.
   - `internal/loomcli/checklist_test.go:398` has a case named for carrying a blocked run's halt reason in full. Covered.
   - The search of `contracts`, `docs/*.md`, `pattern`, `PATTERN.md` and `plugins` found no text that describes the old first-paragraph form. Covered.

3. **The rerun reason passed to `archiveReport` is longer for a non-budget stop.**
   - It goes through `recordRerun` to the round snapshot, then `FixRerun.Reason`, then `fixRerunStatement` (`internal/burlerengine/prompt.go:290`).
   - That function puts it inside one sentence, and the text is still one line with its last period trimmed when there is no log. Covered.

4. **A budget stop behind a merge note now keeps the round.**
   - These comments already say that a budget stop keeps the round, and now hold for this case too: `internal/shedadapters/doc.go:137-139`, `burlerfix.go:39-41`, `burlerfix.go:300-301` and `burlerfix.go:554-559`. Covered.

5. **Tests and fixtures.**
   - The `budgetStopClause` fixture is used only inside its own test function. The rows that use it still check the same outcomes. Covered.
   - `internal/shedrecipe/entries_verifymerge_integration_test.go:164` asserts the gate's own findings, not the halt reason, so it is unaffected.

6. **Repository rules, declared PATTERN changes and commit messages.**
   - The directive declares no PATTERN change, and no `pattern/` text I searched describes this reason.
   - `PATTERN-refusal-way-forward`: the reason now carries the gate's own way forward. Covered.
   - No stencil changes. No commit carries a `Pattern-Departure:` trailer, and none is needed.
   - The `Root-Cause:` trailer names the defect the diff removes. Covered.

**Findings**

None.

**Tool calls**

1. Searched contracts, docs, pattern, plugins and the related packages for wording about the budget stop and halt reason. My context held only a narrower search.
2. Read `archiveReport` and `recordRerun`, and searched for readers of the rerun and pointer reasons. My context lacked the consumers of the rerun reason.
3. Read `doc.go:122-145`, the `BurlerFixProducer` and `Call` doc comments, and the reason assertions in the verify-merge integration test. My context lacked these.
4. Read `fixWork` and `fixRerunStatement`, `unchangeableFindings`, and the recipe gate names. They are one hop past the manifest: the prompt that renders the reason, and the terminal text with no log line.

I created no throwaway repository.
