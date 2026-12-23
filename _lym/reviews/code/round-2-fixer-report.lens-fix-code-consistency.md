```yaml
lens: fix-code-consistency
outcome: reported
```

Task: a consistency check of the F1 and F2 fix change set, covering sibling code and texts.

Sets left unchecked: none. I searched both F1's send sites and F2's claim sites.

**LOW: the F2 texts, where two sibling statements still give the rule without the slash-command exception.**
- `contracts/orchrole/orch-role.md:118` says "A message of theirs from Slack also means they are away, and a line they type in your pane means they are back." This is the text the orch itself acts on, and it now disagrees with the slack help and `docs/overview.md:1226-1228`.
- `internal/slackcli/doc.go:19` says "On a prompt the operator typed it ends the away, and it tells that line from what lym puts in the pane itself." It has no exception either.
- The ruling quoted in F2 names four places, and neither of these is one of them. Adding the exception to these two would go beyond the ruling's list, so that is the fixer's call.

F1 has no findings:
- The two paths that send a pending step again are `recoverPending` and `stepOutcome` (`watcher.go:619` and `watcher.go:697`), and both now go through `resentText`.
- The other `sendStep` calls send fresh steps, and the fresh role pointer (`watcher_reload.go:110`) already uses `WithPresence`.
- `sendStep` stores the new text in `Pending.Text`, so the journal subject match at `watcher.go:665` still holds.
- The old test name remains only in `docs/benchmarks/test-redundancy.md:1785`, a report of a measured run that does not need updating.

Tool calls:
1. Grep for the send and resend sites of pending-step text in non-test Go files, because my context showed only the two files' relevant spans.
2. Grep for the typed-line and away claims across the slack, orch and docs trees. It failed on the pattern's complexity, and my context lacked the list of claim sites.
3. The same search with a simpler pattern, for the same reason.
