```yaml
lens: fix-affected-set
outcome: reported
```

**Findings**

- **LOW** — `internal/shuttleengine/claudeengine/accountrow.go` and `docs/reference/claude-accounts.md:34`. The doc for `rowAccount` and the doc and design text still say a resume probe or transcript read "only reads the row". Resume now decides the row through `decideRow`, still without writing. That holds, but wording that says the probe reads "the row" is slightly stale. I don't count it as a defect, only as a reader-visible wording drift. The review's summary text says the same ("A resume probe and a transcript read only read the row"), so the fix did not introduce it.

- **LOW** — `internal/shuttleengine/claudeengine/transcriptread.go:149-156`. `resolvedConfigDir`, used by `sessionProjectDir` (line 178), still reads `rowConfigDir`, not the launch's decision. The set under F1 is the readers of the account directory around a resume. Two of the three, `CarryTranscript` and `CheckResume`, go through `resumeConfigDir`, and both now follow the launch. `resolvedConfigDir` is a third reader that still follows the stored row. It serves a running session's transcript, which was launched under the stored row, so reading the row is right for it. The review did not name it. No change is needed, but the split is deliberate and is stated nowhere in its doc comment.

- **No finding** — F4. The searched phrase "launched on a directory no account lists" no longer appears in `internal/shuttleengine` or `docs`. The only sibling statement is the `SwitchAccount` doc in `accountswitch.go`, which already matches the new wording.

- **No finding** — F10. "first launch" appears once in the account docs, in the line that was replaced.

- **Unchecked, no tool call spent:** F2 (pattern text), F3 (landing summary), F9 (template whitespace). Their premises are single sites, not sets.

**Tool calls**
1. `grep` for `rowConfigDir`, `resumeConfigDir`, `launchConfigDir` and `resolvedConfigDir` outside tests, to list every reader of the row's directory. My context held only the files the fixer opened.
2. `grep` over docs, pattern and shuttleengine for the old F10 and F4 phrasings, to find sibling statements the fix left stale.
