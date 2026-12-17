```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the F1 change set.

**MEDIUM: `runnerScript` in `internal/gitexec/runner.go` can put the secret in a git's environment.**
- **Changed text:** `unset secret`, `IFS= read -r secret || exit 1`, `while read -r key n; do`.
- **Problem:** only `secret` is unset. Each request line reads the secret into `key`, which is not. If the shell's environment already exports `key`, `read` keeps it exported, so every `sh "$spool/$n.sh"`, git and git's children get `key=<secret>`. Such a child can then forge an answer or request line.
- **Evidence:** `printf 'SECRET git-run-1\n' | env key=old sh -c 'while read -r key n; do sh -c '\''echo "child sees key=$key"'\''; done'` prints `child sees key=SECRET`.
- **Why it matters:** the shell's environment is `childEnv(nil)` plus the wrapper's variables. The arbiter's ruling says the secret is read into an unexported variable, never in the environment, and the new comment on `runnerScript` claims the same. Whether tenter's `env.keep` filtering would drop a `key` variable under the real host git policy is unverified.
- **Fix direction:** `unset key` beside `unset secret`.

I found nothing else wrong in these paths:
- **`startOnce` and `exchange`:** the secret write and the answer prefix check.
- **`addInOwnStart`:** a failed start, a freeze refusal and a `Close` error.
- **Callers of the changed `add` signature:** `Stage`, `StageUpdate` and `treeOverTip`.
- **The new forged-line subtests:** both reach the forged write and were seen failing with the checks removed.

Calls:
- One `sh` pipeline, to confirm that `read` keeps an inherited variable exported; the context had no evidence of it. It created no throwaway repository.
