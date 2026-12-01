```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency, which checks whether the fix agrees with its surroundings. I found three stale texts and nothing else.

1. **LOW**: `internal/shuttleengine/claudeengine/transcriptread.go`, the `knownConfigDirs` doc comment, last paragraph.
   - It still reads "reads the process's own CLAUDE_CONFIG_DIR in place of the first three kinds".
   - The fix added a fourth account-derived kind: the run directories' recorded directories. The word "first" now misses it.
   - `addAccountConfigDirs` runs only when `c.dirs.Board != ""`, and it now also calls `addRecordedConfigDirs`. So the no-board branch drops four kinds, not three.
   - The comment now lists registered accounts, retired list, recorded dirs and the worktree entry's number, in that order.

2. **MEDIUM**: `internal/shuttleengine/claudeengine/doc.go:109-113`, the transcript reader paragraph.
   - It says the reader works "with no run and no shuttle config".
   - It lists the known directories as "each listed account's directory, retired accounts included", plus the env module's directory and `~/.claude`.
   - After the fix, `LocateSessions`, `CarryTranscript` and `CheckResume` all go through `knownConfigDirs`. That path now loads the shuttle config with `shuttleengine.LoadConfig(c.dirs, "shuttle")` and lists `RunDirRoot`.
   - So the "no run and no shuttle config" claim is false for any engine told a board directory.
   - The known-directory list also omits the new source, the `account.json` `config_dir` of each kept run directory.
   - The sibling that doc.go line 71 already documents, `account.json` in the run directory, now has a second reader that this paragraph does not name.

3. **LOW**: `internal/shuttleengine/claudeengine/accountconfig.go:141-143`, the `retiredAccountConfigDirs` doc comment.
   - It reads "A session launched before the list was retired may have recorded its transcripts under one of these directories".
   - It does not say that `account.json` is now the source that survives the `--unset accounts` the warning recommends. A reader would still take the retired list as the only route for such a session.
   - This is a weak finding: the comment is still true, only incomplete.

The `docs/reference/claude-accounts.md` retired-keys paragraph (lines 35-37) is consistent: it makes no claim about the transcript search. The summary bullet, the `knownConfigDirs` and `addAccountConfigDirs` comments, and the new test row agree with each other.

Tool calls:
- grep over `claude-accounts.md`, `doc.go` and `accountconfig.go` for "retired" and "account.json". The fixer's change set did not show these siblings.
- Read `doc.go` lines 105-118, `claude-accounts.md` lines 33-42 and `accountconfig.go` lines 138-146. I needed their exact wording to quote.
