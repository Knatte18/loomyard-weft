```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change to `pattern/PATTERN-file-length.md` for consistency with its siblings.

Findings:

1. **LOW**: the added `- Bound:` line in `pattern/PATTERN-file-length.md` runs well past 120 characters on one line, about 170 after the `- ` marker. The prose skill requires lines under 120 characters, split at a semicolon, and the line has a natural split before `review holds the list closed`. The review's `fix` text prescribed the single line, so the fixer carried it out as proposed. It is the one departure from the file's own conventions. The two existing lines both fit under 120.

No other inconsistency found.
- **Rule section:** the `## Rule` bullet "No file joins the list" still agrees with the new bound. The bound qualifies how the rule is enforced and contradicts nothing in it.
- **`PATTERN.md` line 6:** the index line makes no claim of guard-enforced closure, so it needs no change.
- **`cmd/lym/filelength_test.go`:** `fileLengthFailures` does what the new bound says. It checks each file against whatever entry the map holds, with no notion of an entry being new.
- **`## Enforcement`:** the section's other sentences say nothing about closing the list.
- **Naming rule:** the new line names no tooling.
- **Commit scope:** `dc355afd3` touches only the one file, one line added.

Tool calls: 1
- One `grep` over `PATTERN.md`, `pattern/PATTERN.md` and `cmd/lym/filelength_test.go`, plus `git show --stat HEAD`. I needed the index line, the guard's behaviour and the commit scope, which my context lacked.

No throwaway repositories created.
