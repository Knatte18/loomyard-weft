```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**LOW: the hub test passes even if `ForAgent` never creates the empty login file**
- Changed text: `internal/tenting/agentpolicy_hub_linux_test.go`, the `nest` closure and the new `loginStandIn == account.LoginFile` check in `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount`.
- `nest` runs `: >loginStandIn` before each nested start, so the test makes the file itself. The only other assertion is that the path differs from the real login file.
- Concrete case: `emptyLoginFile` returns a `/tmp` name without creating the file, or removes it before returning. In production tenter's `checkPlaceholderValue` then refuses every nested start, but this test stays green.
- No other test reaches the `Inside()` login branch, since `TestForAgent` never sets the tent mark.
- An `os.Stat(loginStandIn)` on the host side, right after `ForAgentUnder`, would close the gap.

No other correctness findings:
- **`emptyLoginFile`:** a `CreateTemp` or `Close` failure returns an error, and `forAgent` passes it on. The file lies outside `lym_temp`, so the nested start's protected-file check does not refuse it.
- **Callers:** the code-run path I traced (`gatecli`, then `CodeRunConfinement`) resolves and uses the confinement in the same process tree. I saw no caller that hands the `/tmp` path to a process with a different `/tmp`.
- **`tmpdir` refusal:** it fires before any value is filled. I saw no grants fixture in the repository's Go or YAML files that still declares the placeholder, and the new row failed with the check broken.

Tool calls (1 of 6):
- One grep for the code-run confinement callers and `TMPDIR` writers, which my context did not show.

No throwaway repository created.
