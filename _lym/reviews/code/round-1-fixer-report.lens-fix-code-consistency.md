```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check F1's change set for consistency with its surroundings, and re-run F1's own search for the set it had to cover.

Sets left unchecked: none.

no findings

- **F1's set:** the re-run search finds five exported package-level `Run*` functions in `internal/gitexec`, all in `gitexec.go` at lines 447, 463, 471, 488 and 497: `RunGit`, `Run`, `RunWithin`, `RunStdin` and `RunWithEnv`. Each has its own `bannedTokens` entry, and `gitexecRunFunctions` collects all five. The match on `Run` is an unexported variable, `runCommand` (`gitexec.go:76`), and `gitexecRunFunctions` rightly skips it.
- **Siblings and docs:** the file head ("The banned spawns are gitexec's run functions"), the `bannedTokens` doc ("each gitexec run function") and `pattern/PATTERN-test-speed.md:116-117` all agree with the new check. The guard's doc gained a line describing it, and the `allowedSpawners` entry for `cmd/lym/tierpurity_test.go` still holds.
- **Outside the scope of F1:** `VersionLine` and `CheckFloor` (`gitexec.go:228,235`) are exported and not named `Run*`. The base-revision `gitexec.Run` token did not cover them either, so this fix does not make that worse.

Tool calls:
1. Grepped `internal/gitexec` for `Run*` declarations and `PATTERN-test-speed.md` for its gitexec lines, to re-run F1's search; my context held only the `^func Run` grep and not the PATTERN text.
2. Grepped every exported package-level function in the non-test gitexec files, to check whether anything outside the `Run*` prefix affects the set; my context held only the `Run*` names.

No throwaway repositories were created.
