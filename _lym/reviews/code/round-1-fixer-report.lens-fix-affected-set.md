```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-based finding (fix-affected-set).

Unchecked findings: none among the set-based ones (F1, F3, F4, F5, F6). F2 is a single-file measurement with no set to rerun.

- F3 (literal expectations of the command string): every site is covered, including the `HasSuffix` assertion at `command_test.go:727`, which the review did not name. `accountswitch_test.go:307` and the integration test match substrings that did not change.
- F4 (callers of `RecordStatusLine`): `internal/claudecli/cli.go:324` and the interface doc at `accountkeeper.go:77-81` still agree with the new behaviour.
- F5 and F6: no further members found.

Findings:

1. **LOW**: F1's change to `pattern/PATTERN-lym-files.md` (`## Machine-wide state`) now lists the cached status lines, but other lists of the same directory's contents still omit them.
   - `internal/lymdirs/doc.go:12-13`: "the account registry, the usage records, the session ledger and the sample logs, which every hub of the machine shares."
   - `internal/shuttleengine/claudeengine/claudeengine.go:77`: "The machine-wide account registry, usage records, session ledger and sample logs sit under it".
   - `internal/lymdirs/dirs.go:172-173` and `accountregistry.go:51` already include them.
   - The `claudeengine.go` comment is about what sits under the state directory and does not claim to be exhaustive, so `lymdirs/doc.go` is the clearer miss.

Tool calls:
1. `git grep` for descriptions of the account directory: my context lacked the other sites that list its contents.
2. `git grep` for tests expecting the command string: my context held only the two files the review named, plus the integration test.
3. `git grep` for `RecordStatusLine` outside `accountverbs.go`: my context lacked the interface doc and the caller.
4. `git grep` for status line mentions in markdown: it failed on a bad pathspec and returned nothing.
5. `sed` of the `lymdirs` comments plus the markdown grep again: my context lacked `lymdirs/doc.go` and `dirs.go`.

I created no throwaway repositories and changed no files.
