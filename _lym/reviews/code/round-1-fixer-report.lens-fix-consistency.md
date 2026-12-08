```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: checked the change set against its siblings and cross-references.

No findings.

- **Package docs agree with the code.** The `AppendDecisions` doc, the `insertDecision` doc and the `doc.go` sentence each name the same two refusals: an open fence and a heading line in a multi-line text. Each also says how a multi-line text is trimmed, which matches `entryText`. The one-line exemption in `checkMultiLineText` matches `labeledParagraph`, which writes a one-line text on its label's line.
- **The heading check matches the readers.** It calls `isHeadingLine`, the same test the span readers use to end an entry. `decisionsInsertOffset` ends the section only on a line starting `## `, which `isHeadingLine` also accepts. Neither reader counts an indented heading, so none is missed.
- **`decision add` is the only caller.** `AppendDecisions` has one caller outside its package, `internal/loomcli/decision.go:1831`, and the new `errors.Is` case covers it. The amendment rollback before the switch passes the error text through unchanged, so the switch still sees the sentinel.
- **Twins in the review's fixes were all carried out.** The trailing "; close the fence" is gone from the error text, the sentinel wraps both the fence and the heading errors, and the CLI test row checks the new way forward.
- **No other docs need a change.** `docs/overview.md` lists the arguments `decision add` takes but describes neither the record layout nor this refusal.

Tool calls:
1. Grepped the repository for other text about the refusal or the layout, and the docs for `decision add`, because my context held only the changed files.
2. Grepped `decision.go` for the flag help and for other callers of `AppendDecisions`, because my context held only spans of `decision.go`.

I created no throwaway repository.
