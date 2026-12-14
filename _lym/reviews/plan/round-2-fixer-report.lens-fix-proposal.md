```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F15–F18) that the fixer carried out.

**MEDIUM: `_lym/plan/11-static-lym-build.md`, the doc comment with the docker command as an indented code block (F18).** The step fails the card's comment lint as written. The `docker run … lym quarry toc internal/lymdirs/dirs.go'` command is one line of well over 120 characters. `TextReachesLimit` (`internal/commentlint/linelength.go`) exempts only headings, blockquotes, table rows, and a line with a single URL, code span or unbroken word that alone reaches the limit. Indented code is not exempt: `findNewLongLines` checks every line of every block that `commentBlocks` returns. The "indented code" skip in `doc.go` belongs to the line-break rule only. The card should say to split the command with `\` continuations, each line under 120 characters.

**LOW: `_lym/plan/08-release-install.md`, "it checks all three parts … it copies the `lym` part to a temporary file beside `Machine.LymBinary`" (F15).** The checked copy is now made even when steps 1 and 5 are skipped because the installed `lym` already hashes to the manifest's value. Only a mismatch or a probe failure removes it, and only step 5 renames it away. A successful install that skips those steps therefore leaves a `lym`-sized temporary file in the install directory. Before the change, a skipped step 1 made no copy. The card should say the copy is removed when step 5 is skipped.

I found nothing wrong with the F16 or F17 proposals as applied.

Tool calls:
- `sed` of `internal/commentlint/doc.go` and `commentBlocks` in `lint.go`: my context had only `linelength.go` and part of `doc.go`, not whether indented lines are excluded before the length check.
