```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change to `pattern/PATTERN-lym-files.md` § Temp root agrees with every sibling doc and cross-reference.

Findings I left unchecked: none. F1 was the only finding the fixer changed. Its set was every text that states the temp-root and TMPDIR rule, and I searched all of it.

no findings

The change agrees with everything around it:
- `internal/lymtemp/doc.go` already describes the session directory in the same terms as the new bullet: the `s` prefix plus the SHA-256 bytes, created 0700, never swept, and its root taken as the process's own.
- The new Sweep sentence matches doc.go ("a candidate only when its name carries the run prefix").
- The `PATTERN.md` index line for `PATTERN-lym-files` says "temp via `lymtemp`", which still holds.
- The old Rule text and the old "not a run directory" bullet appear nowhere else outside `docs/research`, which is a set of archived benchmark prompts.
- The pattern projection tests passed after the edit.

Throwaway repositories created: none.

Tool calls:
- grep for the Temp root wording across the repo, plus `internal/lymtemp/doc.go`: my context did not have the package doc or the twins of the old wording.
- `git grep` for the Rule text and for files that reference `PATTERN-lym-files`: I needed to know whether a generated index repeats the Rule line.
- grep for "temp" in `PATTERN.md`: I needed that index entry's text.
