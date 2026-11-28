```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F1–F4) that the fixer carried out.

no findings

I checked these cases and none held:
- **F1:** the re-record changes real answers, not just the date: a window name went from `tmux` to `bash`, and one `session-paste` screen capture lost its pre-prompt echo line. The tier0 and tier1 runs over the packages that replay these files passed after the re-record.
- **F2:** a `PlayOutside` caller whose daemon never listed strands would now fail. The notice and PR-review mail tests ran and passed with the check in place. `PlayOutside` is evaluated before the delivery is built, so its cleanup runs after the daemon's.
- **F3:** each failing row depends on its own branch of the cleanup check, so it fails with that branch removed. This is from reading the code; I ran no mutation.
- **F4:** the new file name agrees with the row's Done text.

I made no further tool calls.
